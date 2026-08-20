# Engineering — Debug Tooling Install

*What to install on a workstation to drive the debug observability layer
interactively, and how. Nothing here is required to build, test, or ship the
game — the whole layer also runs headless through gdUnit4 with none of it.*

See [Engineering — Debugging and Observability](Engineering-Debugging-and-Observability)
for what the tooling is *for*.

---

## What you need, and why

| Thing | Version | Why | Required? |
|---|---|---|---|
| **Godot** | 4.7.1 (`.godot-version`) | The editor must be open — godot-mcp has no headless mode | already have it |
| **Node.js** | 20+ | godot-mcp's server is a Node process | **only for the live loop** |
| **godot-mcp** | latest | Freeze the clock, inject input, step frames, query `WaveObserver` from a session | **only for the live loop** |

If you skip all of this, you lose nothing but convenience: the same observables
are reachable from `game/tests/` suites in the headless gate.

---

## 1. Node.js

macOS, either route. Homebrew is simplest:

```sh
brew install node
node -v      # must print v20 or higher
```

Or nvm, if you want per-project versions:

```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
nvm install 20
nvm use 20
```

Node is used by nothing else in this project — not the game, not the tests.
It exists solely for this tool.

## 2. The godot-mcp addon

From the repository root:

```sh
npx @satelliteoflove/godot-mcp --install-addon "$(pwd)/game"
```

This writes `game/addons/godot_mcp/`.

**That directory is gitignored and must stay untracked.** `test/repo_hygiene.sh`
enforces it from both directions — nothing tracked under the path, and the
ignore rule still present. Two reasons:

1. `tools/package_engine_bundle.sh` ships the designer editor bundle
   (`.github/workflows/release-engine.yml`) via a raw `git archive HEAD --
   game`, unfiltered by `game/export_presets.cfg`'s own `addons/*` exclusion
   — that filter only applies to a compiled export. A committed addon would
   ride straight into a designer's live editor project.
2. `ci/vendor-gdunit4.sh verify` fingerprints `game/addons/` believing gdUnit4
   is its only tenant.

The trade: the version is not pinned in-tree, so two machines can run different
godot-mcp versions. Accepted — it is an aid, not a dependency of the build.

## 3. Enable the plugin

In the Godot editor, with the project open:

**Project → Project Settings → Plugins → godot-mcp → Enable**

This is a GUI click. There is no scripted equivalent.

## 4. Point your MCP client at it

Register the server with whatever client you use. The addon binds to
`127.0.0.1`; only one client may hold the session at a time — a second queues
rather than taking over.

## 5. Verify

With the editor open and the game running, ask for one snapshot:

```gdscript
JSON.stringify(get_tree().root.get_node("UnseeingMain").observer.snapshot(0.0))
```

A dictionary with `slots`, `sources` and `wall_rects` means the whole chain is
live. A dictionary carrying only `unavailable` means the observer is there but
could not see — read the reason; it is never a zero and never an empty array.

---

## Troubleshooting

| Symptom | Cause |
|---|---|
| `command not found: npx` | Node not installed, or the shell has not picked it up — reopen the terminal |
| Tools listed but every call fails | Editor not open, or the plugin not enabled |
| Client connects, then hangs | Another MCP client already holds the session |
| `take_explanation` returns `{"pending": true}` forever | The physics frame has not run. The observer uses `ProcessMode::ALWAYS` so a paused tree is *not* the cause — check the game is actually running |
| A new `#[func]` is invisible | The Rust extension was not rebuilt. Godot cannot see a class until the library is |

## Uninstall

```sh
rm -rf game/addons/godot_mcp
```

Nothing else in the tree refers to it.
