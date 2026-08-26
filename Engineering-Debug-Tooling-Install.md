# Engineering — Debug Tooling Install

What to install on a workstation to drive Godot's editor through MCP. Nothing
here is required to build, test, run, or ship the game; `WaveObserver` remains
reachable through the gdUnit4/headless paths described in
[Debugging and Observability](Engineering-Debugging-and-Observability).

Sources of truth: `.mcp.json`, `tools/setup-mcp.sh`, `.gitignore`,
`test/repo_hygiene.sh`, and
`docs/superpowers/mcp/godot-mcp-loop.md`. The full Debian and `hp-local`
onboarding/change ledger is `docs/hp-local-development-setup.md`.

---

## What you need

| Thing | Version | Owner | Required? |
|---|---|---|---|
| Godot | `4.7.1.stable.official` | `.godot-version` | graphical editor session only |
| Node.js | 20+ | checked by `tools/setup-mcp.sh` | live MCP loop only |
| godot-mcp | exactly `@satelliteoflove/godot-mcp@4.1.0` | `.mcp.json` and `tools/setup-mcp.sh` | live MCP loop only |

The MCP declaration and addon installer carry the same 4.1.0 literal and must
move together. `GODOT_MCP_VERSION` is not an override: the installer rejects
it so the two halves cannot silently drift.

## Install in an isolated worktree

Never enable the addon in the durable primary checkout. Bootstrap the task
worktree first, require a clean tracked tree, then run:

```sh
set -eu
repo=$(git rev-parse --show-toplevel)
cd "$repo"
. "$HOME/.cargo/env"
CARGO_BUILD_JOBS=4 CARGO_NET_OFFLINE=true RUSTUP_AUTO_INSTALL=0 \
  tools/bootstrap.sh
/usr/bin/env -u GODOT_MCP_VERSION ./tools/setup-mcp.sh
test "$(sed -n 's/^version="\([^"]*\)"$/\1/p' \
  game/addons/godot_mcp/plugin.cfg)" = 4.1.0
git check-ignore -q game/addons/godot_mcp/plugin.cfg
test -z "$(git status --short)"
```

The installer may populate npm's shared cache; inventory that state rather
than deleting it broadly.

`game/addons/godot_mcp/` is intentionally ignored, untracked, and excluded
from exports. `test/repo_hygiene.sh` requires both the ignore rule and the
absence of tracked files there. Each worktree installs its own copy. This
editor-only bridge must never become a game, build, test, bundle, or deploy
dependency.

## Enable without keeping project mutations

Before enabling, require `game/project.godot` byte-identical to tracked `HEAD`
and capture its bytes, SHA-256, UID, GID, and mode. Open this worktree's
`game/project.godot` in the pinned graphical editor, then choose:

**Project → Project Settings → Plugins → Godot MCP → Enable**

Godot MCP 4.1.0 writes more than the enabled-plugin row. It also writes the
`MCPGameBridge` autoload and exactly four `godot_mcp/*` settings. Disabling the
plugin does not remove all of that state, so deleting the addon directory is
not an uninstall.

For a normal local session, use the default loopback endpoint
`127.0.0.1:6550` and only one client. The checked-in `.mcp.json` starts the
pinned stdio server.

## Remote `hp-local` editor

The remote proof keeps existing default-port clients untouched and reserves
loopback port **16550** at both ends. Set the addon's project override to 16550,
set the owned stdio process to `GODOT_HOST=127.0.0.1` and `GODOT_PORT=16550`,
and use a PID-owned SSH lease. The reviewed command is:

```text
ssh -N -T \
  -o BatchMode=yes \
  -o ExitOnForwardFailure=yes \
  -o ForkAfterAuthentication=no \
  -o ControlMaster=no \
  -o ControlPath=none \
  -o ControlPersist=no \
  -o PermitLocalCommand=no \
  -o UpdateHostKeys=no \
  -o StrictHostKeyChecking=yes \
  -o ServerAliveInterval=15 \
  -o ServerAliveCountMax=3 \
  -L 127.0.0.1:16550:127.0.0.1:16550 \
  hp-local
```

Inspect both the base and complete `ssh -G` configurations first; refuse
inherited forwards, proxying, local commands, shared control sockets, or
fork-after-authentication. Never bind a wildcard address and never kill or
race an unrelated client on port 6550.

For a cross-host evidence run whose absolute deadline is signed before work,
require `systemd-timesyncd.service` active and
`timedatectl show -p NTPSynchronized --value` to report `yes` on `hp-local`.
Without synchronized clocks, stop instead of issuing a signed deadline. The
dated proof used one 1200-second start-through-cleanup deadline, with the final
30 seconds reserved for cleanup; the detailed ownership and deadline contract
lives in `docs/superpowers/mcp/godot-mcp-loop.md`.

If the normal application-integrated MCP connection cannot provide an isolated
owned session, use a separately owned direct stdio process for the same pinned
4.1.0 package. The attempt-7 controller, run on 2026-08-26, used exact Node 22.23.2,
fixed `GODOT_HOST`/`GODOT_PORT`, disabled its usage log, owned its child PID,
and left unrelated MCP clients alone. That hardened controller is a dated
evidence fallback, not an extra game dependency and not the ordinary onboarding
path.

## Verify the editor before the game

List tools and require the exact server/addon version, project path, Godot
version, configured main scene, and editor state. An editor-only smoke may then:

1. open a scene;
2. read its scene tree;
3. select one returned node and read the selection back;
4. take one bounded editor-viewport screenshot for transient visual review;
5. require no new editor errors; and
6. save no scene, resource, node, setting, or source change.

This proves the editor bridge, not the runtime game. Starting the game frozen,
injecting movement, stepping frames, reading `WaveObserver`, validating runtime
meshes, and checking game-process logs are separate calls with separate
evidence. Never report an editor-only smoke as that runtime proof.

The successful `hp-local` editor-only check ran on 2026-08-26 as attempt 7.
Its evidence root retains the earlier dated path
`/home/galchenko/.local/state/unseeing/mcp-setup/2026-08-25`. It completed the
4.1.0 handshake, identified Godot UI `4.7.1-stable (official)` (CLI identity
`4.7.1.stable.official.a13da4feb`), opened
`res://scenes/level_02.tscn`, selected and confirmed
`/root/Level02/Room`, and captured a 640×432 editor image for transient visual
acknowledgement (SHA-256
`ae6148b621b4a63c4a2d776e0e705b5ee95d45c76917e96700c04318a3ea6a82`).
The image and acknowledgement were then deleted. The editor error cursor
stayed 0 → 0. No runtime game, movement, or `WaveObserver` call was attempted
in that MCP run; the game's native/Web/Linux proof is recorded separately on
[Build, Test, Deploy](Engineering-Build-Test-Deploy).

## Close and restore

For an ordinary manual session, in order:

1. stop the game, if one was started, and close the owning MCP client;
2. Disable Godot MCP in the editor, then close the editor;
3. require the post-disable `project.godot` diff to contain only the surviving
   `MCPGameBridge` autoload and four `godot_mcp/*` settings;
4. stop on any unrelated byte and preserve recovery evidence;
5. remove only an exact session-owned `game/override.cfg`, if created;
6. restore the captured `project.godot` bytes and verify exact SHA-256, UID,
   GID, and mode; record old/new inode identity as a fact, but do not require
   inode equality or timestamp equality; and
7. require clean tracked status and absence of owned editor/client/listeners.

The dated automated proof stopped its owned editor while the plugin was still
enabled. Godot had atomically canonicalized and replaced `project.godot`; the
proof accepted the exact previously observed canonical enabled form under its
content-and-metadata guard, then restored exact tracked `HEAD`. It finished
with the editor, controller, SSH tunnel, and both 16550 listeners absent; both
tracked trees clean; and the pre-existing usage log unchanged.

The ready isolated worktree
`/home/galchenko/src/unseeing/.worktrees/hp-local-mcp-setup`, branch
`chore/hp-local-mcp-setup` at `d6285b0`, was deliberately retained after the
proof. Its tracked tree is clean; its ignored addon, `.godot/`, Rust target,
and evidence-helper roots are retained for development. No editor, controller,
tunnel, listener, deadline, or project-remnant state remains live.

Keeping the ignored addon for another session in the same worktree is normal.
Removing it requires a recorded manifest and exact path/type/owner/mode/hash
checks before deleting only those entries. Worktree disposal is a separate,
guarded operation. Never use a broad recursive delete as the restoration
procedure, and never delete shared npm or Godot caches without a complete
ownership proof.

## Troubleshooting

| Symptom | Cause / response |
|---|---|
| `command not found: npx` | Install Node 20+ and reopen the shell. |
| Tools list, but calls fail | Check the graphical editor, plugin enablement, exact endpoint, and owning client. |
| A second client is rejected | Close the endpoint owner; clients are not queued and cannot take over. |
| A new Rust `#[func]` is absent | Rebuild this worktree's GDExtension before opening the editor. |
| `take_explanation` stays pending | The required physics frame did not run; verify that the runtime game, not merely the editor, was started. |
| `project.godot` has an unrelated diff | Preserve it and stop. Do not restore over unexplained bytes. |
