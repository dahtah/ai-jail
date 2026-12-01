# Running vibe and Kaimon inside ai-jail

This guide documents a setup for two related workflows:

1. **`vibe` (the Mistral Vibe agent) running inside an ai-jail sandbox** —
   so the agent can only read/write the project directory and paths you
   explicitly expose.
2. **Kaimon (the Julia MCP server) and its Julia REPL sessions running in
   the same sandbox** — so the code the agent evaluates in Julia is jailed
   too, not just the agent.

The `scripts/aivibe` launcher implements both. Everything below was
verified on Ubuntu 24.04 with ai-jail 2.9.0+, vibe 2.26 (uv tool install),
Julia 1.13 (juliaup) and Kaimon 2.8.

> **Note on the Rust CLI transition.** Mistral Vibe's front-end is already
> the Rust TUI, but it is shipped *inside* the Python wheel: the `vibe`
> command is still a Python entry script (that is what makes the venv-root
> bind below necessary), and updates flow through uv/pip/Homebrew. If a
> future release ships a standalone Rust binary instead, the explicit
> venv map becomes unnecessary for vibe — but everything else here
> (`~/.vibe` state, `MISTRAL_API_KEY`, the Kaimon workflow) is
> implementation-independent.

```
┌──────────────────────── one bwrap sandbox ────────────────────────┐
│                                                                    │
│  vibe (agent) ──HTTP localhost──> Kaimon server ──ZMQ ipc──> REPL  │
│      │                              │                       │     │
│  project dir (rw)          ~/.julia (read-only)      jail depot rw  │
│                            + julia (read-only)      (packages,     │
│                                                   registries,     │
│                                                   compiled cache) │
└────────────────────────────────────────────────────────────────────┘
```

## Why this shape

- **The agent is fallible and may be steered by content it reads**
  (prompt injection). The jail limits the damage: outside the sandbox it
  can only touch the project directory.
- **A jailed agent must not poison your Julia depot.** With a writable
  shared `~/.julia`, sandboxed code could edit a package's source under
  `~/.julia/packages/...` or plant a bad precompile cache — and you would
  execute that code later in your *own* REPL, outside the jail. It could
  even replace the Julia binary under `~/.julia/juliaup/`. The split
  depot below makes your real depot read-only to the sandbox.
- **Kaimon's architecture fits this naturally.** The headless MCP server
  (`julia -m Kaimon --headless`) does not evaluate code itself; it spawns
  REPL sessions (`start_session`) as child processes with
  `--project=<jailed project>`, connected back over an ipc socket. Server
  and REPL are jailed together, automatically.

## One-time setup

### 1. Fix the AppArmor/userns issue (Ubuntu 24.04+ with newer kernels)

On Ubuntu with `kernel.apparmor_restrict_unprivileged_userns = 1` (the
distro default) and recent HWE kernels, unprivileged bwrap fails with
`bwrap: loopback: Failed RTM_NEWADDR: Operation not permitted`. Create
`/etc/apparmor.d/bwrap`:

```
abi <abi/4.0>,
include <tunables/global>

profile bwrap /usr/bin/bwrap flags=(unconfined) {
  userns,

  include if exists <local/bwrap>
}
```

then load it: `sudo apparmor_parser -r /etc/apparmor.d/bwrap`.

### 2. One credential in, no keyring exposure

The sandbox never gets your desktop session bus, so it cannot read the
GNOME keyring — that is deliberate: with the bus forwarded
(`--session-bus`/ai-jail `--systemd-user`), *anything* in the sandbox can
read every secret in your unlocked keyring. Instead, `aivibe` resolves
the Mistral API key on the **host**, in this order:

1. `MISTRAL_API_KEY` already set in the host environment;
2. `~/.vibe/.env` (vibe reads it itself inside the sandbox; create it
   once with `vibe --setup`);
3. the system keyring — read on the host with the same attributes vibe
   itself uses (python-keyring service `ai.mistral.vibe`, account
   `MISTRAL_API_KEY`; the legacy service name `vibe` is also tried),
   then passed into the sandbox as `MISTRAL_API_KEY`. The lookup uses
   `secret-tool` if installed, else the `keyring` python library via
   the vibe venv's own interpreter (the exact backend vibe uses, so
   SecretService/KWallet/macOS Keychain and unlock prompts behave the
   same), else a raw `secretstorage` scan with system python3. If the
   keyring exists but cannot be read, the reason is printed instead of
   a silent "not found".

Only the single key ever enters the sandbox, which is exactly the
credential the agent needs anyway. `--no-keyring` skips step 3.
(Caveat: ai-jail passes `--env` values on its command line, so the key
is briefly visible in `ps` output to your own user — the same trust
level as the keyring file itself.)

Kaimon's API key already lives in `~/.config/kaimon/config.json`; no
keyring involved.

### 3. Allow your project in Kaimon

`start_session` only spawns REPLs for projects listed in
`~/.config/kaimon/projects.json` (add entries in the Kaimon TUI Config
tab, or edit the file). Paths inside the sandbox must match the paths
you pass the agent.

### 4. Warm the jail depot (done automatically by `aivibe`)

Your shared `~/.julia` is mounted **read-only** into the sandbox, and a
separate, jail-owned depot (first entry of `JULIA_DEPOT_PATH`) receives
all writes: new packages, registries, compiled caches. Reading still
resolves against your existing packages, so nothing is re-downloaded.

One caveat: *precompiling* inside the sandbox can fail for packages whose
initialization touches syscalls ai-jail blocks — notably ZMQ, whose
libzmq aborts when interface enumeration (`getifaddrs`) returns EPERM.
The fix is to precompile once, **outside** the jail, into the jail depot:

```bash
JULIA_DEPOT_PATH=~/.local/share/ai-jail/cache/xdg/julia-jail:~/.julia \
JULIA_LOAD_PATH=~/.julia/environments/apps/Kaimon \
  julia --startup-file=no -e 'using Kaimon'
```

`aivibe --with-kaimon` runs this automatically when the jail depot has
no compiled cache yet. Re-warm after upgrading Kaimon or Julia.

The jail depot persists at `~/.local/share/ai-jail/cache/xdg/julia-jail`
(that is what `~/.cache` inside the sandbox maps to, via the default
toolchains feature — keep toolchains enabled). It is disposable:
`rm -rf` it and re-warm to reset everything the sandbox ever installed.

## The launcher

```
scripts/aivibe [--with-kaimon | --with-julia] [--kaimon-port N]
               [--kaimon-wait SECONDS] [--monitor-repl]
               [--no-keyring] [--session-bus] [--skip-warm]
               [--no-terminal-passthrough] [--no-sandbox-notice]
               [--ai-jail PATH] [--dry-run] [--] [vibe args...]
```

- Plain mode (default): vibe runs jailed with the project directory as
  the blast radius, filtered network egress (API + package hosts), the
  uv tool venv read-only, and `~/.vibe` read-write.
- `--with-kaimon`: additionally starts a jailed headless Kaimon in the
  same sandbox, waits for it to listen, then execs vibe; Kaimon is killed
  when vibe exits. Your shared `~/.julia` is mounted read-only and the
  jail depot is used for all writes.

  That wait is the one place this setup can look broken: **Kaimon writes
  nothing until it is about to listen**, and loading it in-jail takes
  20-40 s on an idle machine — more under load. A short wait therefore
  looks exactly like a crash ("failed to start", empty log). `aivibe`
  waits `--kaimon-wait` seconds (default 180) and prints a progress line
  every 15 s, so silence is now distinguishable from a hang.
- `--with-julia`: no Kaimon, no MCP server, no port. vibe runs directly
  (so ai-jail's direct-terminal handling still keys off its name) with
  `~/.julia` and `~/.juliaup` read-only, the jail depot as
  `JULIA_DEPOT_PATH`, and the version-pinned Julia `bin/` prepended to
  `PATH` — the agent simply runs `julia` in the project environment.

The two Julia modes are mutually exclusive; `--with-kaimon` already
mounts Julia.

### Direct Julia, without Kaimon

Use this when the project does not need Kaimon's REPL sessions (no
long-lived evaluated state, no gate mirroring) and you only want the
`julia` the agent invokes to be sandboxed:

```bash
aivibe --with-julia                        # Pkg egress via the filtered proxy
aivibe --with-julia -- -p 'run the test suite'
```

Differences from `--with-kaimon`, and why:

- **Filtered egress instead of `--network`.** No in-jail MCP endpoint is
  needed, so the sandbox stays in its own network namespace. `aivibe`
  adds `pkg.julialang.org` and `julialang-s3.julialang.org` to the
  allowlist, because ai-jail's default registry list
  (`TOOLCHAIN_REGISTRY_HOSTS`) has no Julia entries and `Pkg` downloads
  honor the proxy but only for allowlisted hosts.
- **The depot split still applies.** `~/.julia` and `~/.juliaup` are
  read-only; `JULIA_DEPOT_PATH` puts the jail-owned depot first, so
  `Pkg.add` and precompilation write only under `~/.cache/julia-jail`.
- **Precompilation caveat is unchanged.** A package that precompiles
  for the first time *inside* the jail can abort (ZMQ: libzmq dies when
  `getifaddrs` returns EPERM). Warm it on the host first:

  ```bash
  JULIA_DEPOT_PATH=~/.local/share/ai-jail/cache/xdg/julia-jail:~/.julia \
    julia --startup-file=no --project=<project> -e 'using Pkg; Pkg.instantiate()'
  ```

### Network posture notes

- **Plain mode** uses ai-jail's default filtered egress
  (`--allow-host api.mistral.ai` is added explicitly so stock ai-jail
  versions, which don't know vibe as an API agent, still allow the
  model API).
- **`--with-julia`** also stays on filtered egress and adds Julia's
  package hosts (`pkg.julialang.org`, `julialang-s3.julialang.org`) to
  the allowlist: ai-jail's built-in registry list has no Julia entries,
  and `Pkg` honors the proxy only for allowlisted hosts. If a project
  pulls git dependencies from other hosts, add them with `--allow-host`
  via ai-jail's config rather than switching to `--network`.
- **`--with-kaimon` implies `--network`.** This is currently required
  for two reasons:
  1. ai-jail's filtered-egress proxy forces `http_proxy` with an empty
     `no_proxy`, so proxy-respecting HTTP clients inside the sandbox
     cannot reach *any* localhost service, including the jailed Kaimon.
     (Proposed ai-jail improvement: keep `no_proxy=localhost,127.0.0.1`
     in filtered mode — safe because the netns is isolated anyway.)
  2. Julia's Pkg needs registry/package downloads.

  With `--network` the sandbox shares the host network namespace, so:
  - The jailed Kaimon must not collide with a host Kaimon. By default
    `aivibe --with-kaimon` uses port 2828 **and refuses to start if
    something already listens there** — stop your host Kaimon first
    (this is the safe default: it guarantees the agent talks to the
    *jailed* server, not silently to your host one). To run both at
    once, pass `--kaimon-port 2830` and point the jailed vibe's MCP
    config at that port.
  - The vibe MCP config (`~/.vibe/config.toml`) entry for Kaimon should
    use `http://localhost:2828` with the same bearer key — with the
    host Kaimon stopped, that endpoint resolves to the jailed server.

### Example invocations

```bash
aivibe                                     # jailed vibe, filtered egress
aivibe -- --print-system-prompts           # vibe args pass through
aivibe --with-kaimon                       # + jailed Kaimon + Julia REPLs
aivibe --with-kaimon --kaimon-port 2830    # host Kaimon keeps 2828
```

Note: `aivibe` always passes `--no-status-bar`. ai-jail's vt100
status-bar overlay reprints its `path | command` line on every redraw,
which garbles full-screen TUIs like vibe's Rust terminal (the same
class of problem ai-jail already handles for opencode with
direct-terminal passthrough — the PR branch teaches it about vibe
too, and plain mode runs vibe as the jail command directly so that
detection applies). The PTY proxy — ai-jail's terminal
escape-sequence filtering, a security layer — stays active either
way; only the status line goes away.

`aivibe` also enables ai-jail's `--terminal-passthrough` by default
(opt out with `--no-terminal-passthrough`): without it, the PTY proxy
drops the `OSC 52` escape sequences that terminal apps use for
clipboard copy and paste, so nothing the TUI copies reaches your
clipboard. With it, the alt-screen vt100 reconstruction (the actual
escape filtering) still runs — what passthrough adds is the OSC
allowlist (window title, clipboard, color queries) and forwarding of
terminal reply sequences. The tradeoff to know about: the sandboxed
TUI can write to your clipboard (that is the feature) and can request
clipboard *reads*; whether the terminal answers a read request is up
to your terminal (GNOME Terminal/VTE does not; some others do). If
that matters, or you never copy from the TUI, disable it and use the
terminal's own selection paste.

### What `--session-bus` is for

`--session-bus` adds ai-jail's `--systemd-user` (session bus + full
keyring access). You should not need it: the default key resolution
(above) already covers every case without it, and it exposes your whole
keyring rather than one key. It exists for workflows that genuinely
require other session services.

### Telling the agent it is jailed (on by default)

The agent does not inherently know it is sandboxed — the `(jail)` shell
prompt is invisible to it — so by default `aivibe` injects a **sandbox
notice** into the session. vibe reads `$VIBE_HOME/AGENTS.md`
(`~/.vibe/AGENTS.md`) as user-level instructions on every session, so the
launcher generates a notice describing the actual restrictions (private
tmpfs `$HOME`, which host paths are mounted and read-only vs read-write,
the network posture, that only `MISTRAL_API_KEY` is exposed, that
`/tmp` is disposable) and overlays it at `~/.vibe/AGENTS.md` inside the
jail via ai-jail's `--rw-map SRC:DEST` (read-write: an ro map destination
is a trusted boundary in ai-jail v3 and would make the launcher's own
`--rw-map ~/.vibe` be dropped as overlapping it):

- the host `~/.vibe/AGENTS.md` is never modified — the overlay is a
  sandbox-internal mount; if the host file exists, its content is
  concatenated in front of the notice so nothing is lost;
- the temp file holding the notice lives only for the duration of the
  run and is deleted on exit;
- `AIVIBE_SANDBOX=1` is also set in the jail environment as a
  machine-readable marker for scripts/hooks.

Disable with `--no-sandbox-notice` (e.g. if your own `~/.vibe/AGENTS.md`
already documents the sandbox and you do not want the extra section).

## Security summary

What this setup gives you:

- Agent blast radius = project directory + explicit maps. Private home
  by default; everything outside the project needs an explicit door.
- Your Julia depot and the Julia binary are read-only to the sandbox —
  a prompt-injected agent cannot plant code you would later run outside.
- One credential visible (the Mistral API key, in `~/.vibe/.env`), not
  your keyring. GitHub/AWS/etc. credentials stay out (ai-jail defaults).
- The agent is told it is jailed (sandbox notice in the session's
  user-level instructions), so it does not waste turns probing host paths
  that are not mounted.
- Anything the agent installs lands in the disposable jail depot and
  only ever executes inside the sandbox.

What it does *not* give you:

- It is not a malware boundary. Like any container/sandbox on the same
  kernel, a determined attacker controlling the code can try kernel
  exploits. For genuinely hostile workloads use a disposable VM.
- Prompt injection is not *detected*; it is *contained*. Keep the blast
  radius small (this setup), keep extra credentials off, review git
  diffs before pushing.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `✗ Refusing trusted config store inside project: ~/.config/ai-jail` | You launched from a directory that *contains* the ai-jail config store — usually `$HOME` itself. ai-jail v3 refuses project directories containing the trusted store, because the project is mounted read-write into the sandbox and the store would become writable by sandboxed code. `cd` into the actual project directory and run `aivibe` from there; or set `XDG_CONFIG_HOME` to a directory outside the project before launching. `aivibe` detects this case up front and prints an explanation. |
| `bwrap: loopback: Failed RTM_NEWADDR` | AppArmor userns restriction — see setup step 1. |
| `ModuleNotFoundError: No module named 'vibe'` | Old ai-jail binding only the venv `bin/`; fixed upstream (venv-root bind), or pass `--map ~/.local/share/uv/tools/mistral-vibe` manually. |
| ZMQ `ProcessSignaled(6)` during Kaimon start | Cold precompile inside the jail (seccomp blocks `getifaddrs`, libzmq aborts). Warm the depot: setup step 4, or `aivibe --with-kaimon` without `--skip-warm`. |
| Kaimon `SERVER FAILED` / port never opens / "jailed Kaimon failed to start" | On failure `aivibe` writes a report to `.aivibe-kaimon-error-<pid>.log` in the project directory (host-visible; `/tmp` is a tmpfs inside the jail and the PTY proxy can garble the on-screen tail). Its header carries the diagnosis — julia path and version, port, seconds waited, the process `state` (`R`/`S` = still running, `T` = stopped by job control, `D` = uninterruptible I/O, `Z`/`gone` = it died), its exit status, log size, and a `likely:` line — followed by the full Kaimon log. A **zero-byte log is normal mid-startup**: Kaimon prints nothing until it is about to listen, so `state: R/S` + `log bytes: 0` means "still loading, give it more time" (`--kaimon-wait`), while `state: gone` + `log bytes: 0` means it exited before writing anything (usual cause: the port was already bound in the jail, which Kaimon reports only in its own log). A zero-byte log with a *long* silence that never ends points at a cold precompile or a depot lock — rerun without `--skip-warm`. |
| `aivibe: port 2828 is already in use` immediately after a previous `aivibe --with-kaimon` | `--with-kaimon` shares the host network namespace, so a returning run must not leave its listener behind. `aivibe` now kills *and waits for* the jailed julia before exiting, which closes that window; the check can still trip on a real host Kaimon, or on a jailed Kaimon that is refusing to die (`kill -0` the pid in the report). Stop the host Kaimon or pass `--kaimon-port`. |
| `julia: not found` inside the jail | juliaup's launcher symlinks may hardcode a home spelling that does not exist inside the sandbox (hosts with two paths to `$HOME`). The launcher sidesteps this by invoking the version-pinned binary under `~/.julia/juliaup/julia-*/bin/julia` directly. `--with-julia` maps `~/.juliaup` and prepends that same pinned `bin/` to `PATH`, so `julia` resolves either way. |
| `MCP server 'kaimon' failed to connect: mcp_transport_failed` in `--with-julia` | Expected: `~/.vibe/config.toml` still lists the Kaimon and nelson MCP servers, and this mode starts no Kaimon. Harmless (the session continues); remove or comment those entries if the warning is noise you care about. |
| `start_session` refuses a project | Add the project to `~/.config/kaimon/projects.json` (TUI Config tab). |
| jailed vibe cannot reach jailed Kaimon | You are in filtered-egress mode; localhost HTTP goes through ai-jail's CONNECT bridge. Use `--with-kaimon` (implies `--network`) or fix ai-jail's `no_proxy` handling. |
| Kaimon updates broke the warm cache | Re-warm the jail depot (setup step 4). |
