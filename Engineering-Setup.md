# Engineering — Setup

From a fresh clone to a running world. Four tools, one command.

Sources of truth: `.godot-version`, `rust/rust-toolchain.toml`,
`tools/lib/engine.sh`, `tools/bootstrap.sh`, `tools/bootstrap.ps1`,
`tools/run_game.sh`, `ci/pipeline.sh`, and the audited Debian guide
`docs/hp-local-development-setup.md`.

---

## 1. What to install

| Tool | Version | Why | Without it |
|---|---|---|---|
| **Godot** | exactly `.godot-version` (`4.7.1.stable`) | the engine. The extension ABI is version-sensitive; a nearby 4.x is not a substitute. | every tool here refuses, naming the version it found |
| **rustup** | any | `rust/rust-toolchain.toml` pins the compiler; rustup is what honours a pin. A distro or Homebrew cargo cannot. | `tools/bootstrap.sh` installs it for you |
| **A C linker** | any | Rust needs one even for pure-Rust crates. | the bootstrap refuses before building, naming the package |
| **gdtoolkit** | `4.*` | `gdformat` and `gdlint` gate every commit and every pipeline run. | `ci/pipeline.sh` refuses in its first two milliseconds |

Per platform, the C linker is:

- **Linux** — `sudo apt install build-essential curl` (or your distro's equivalent)
- **macOS** — `xcode-select --install`
- **Windows** — Visual Studio 2022 Build Tools with **Desktop development with
  C++**, the Windows SDK, and the C++ tools for your editor's architecture

`gdtoolkit` comes from `pipx install "gdtoolkit==4.*"` on every platform.

## 2. How Godot is found

One search, owned by `tools/lib/engine.sh` and mirrored in PowerShell inside
`tools/bootstrap.ps1`. Every script that runs the engine — the bootstrap, the
pipeline, all eight probes, the vendoring tool, the macOS export, `run_game` —
goes through it. Install the editor however you like:

- `godot`, `godot4`, `godot-4`, `godot-editor`, `Godot` on `PATH`
- `/opt/homebrew/bin`, `/usr/local/bin`, `/usr/bin`, `~/bin`
- `/Applications/Godot.app`, `~/Applications/Godot.app`
- Scoop, WinGet, `%LOCALAPPDATA%\Programs\Godot`
- **the official archive under its own shipped filename** —
  `Godot_v4.7.1-stable_linux.x86_64`, `Godot_v4.7.1-stable_win64_console.exe` —
  on `PATH`, beside the checkout, or in `godot-bin/`
- a repository-local `godot-bin/godot`

Three properties are worth knowing because they are what the search is *for*:

**It is version-aware.** The first candidate that *satisfies the pin* wins, not
the first that exists. A machine holding both a 4.7 snap and a 4.7.1 in `~/bin`
gets the 4.7.1. Widening the name list is only safe because of this; a
first-that-exists list would have picked the wrong engine on the very machine
the search was widened for.

**A Mono/.NET build of the pinned version is accepted.** `.godot-version` pins a
version, not a build flavour, so `mono` and `double` are dropped as whole fields
before the comparison. The match then has to land on a field boundary, so a pin
of `4.7.1` cannot swallow `4.7.10`.

**`GODOT=` is used and gated, never trusted.** An explicitly named editor that
fails the pin is refused rather than silently replaced by a search hit — whoever
named it meant it. `ci/pipeline.sh` hands `GODOT` down to every child script for
that reason.

```sh
GODOT=/path/to/godot tools/bootstrap.sh
```

```powershell
.\tools\bootstrap.cmd -Godot C:\path\to\Godot_v4.7.1-stable_win64_console.exe
```

## 3. The one command

```sh
tools/bootstrap.sh                      # macOS, Linux
git config core.hooksPath .githooks     # once per clone
```

```powershell
.\tools\bootstrap.cmd                   # Windows
git config core.hooksPath .githooks
```

In order, it: gates the engine, resolves or installs rustup, installs the
pinned toolchain, checks for a C linker, builds the core `--release --features
editor-docs`, lets the engine import, and runs the class census. It prints
`bootstrap: OK` only after all classes registered — the expected count lives in
`ci/engine_class_count`, and a mismatch names that file.

**The engine gate runs first, before any of the Rust work.** It costs a sixth of
a second and needs nothing the build produces, so a wrong or missing editor is
reported immediately rather than after a full release build.

`core.hooksPath` is not optional in practice: the pre-commit hook owns the 5 MiB
size guard and the GDScript-placement policy, and an unconfigured clone commits
past both without a word.

### Audited Debian 13 / `hp-local` baseline

For a complete Debian workstation rather than the short bootstrap path, follow
`docs/hp-local-development-setup.md` in the game repository. It is both a
step-by-step onboarding guide and the change ledger for `hp-local` (host
`antisleep`, x86_64 Debian 13). Do not copy its dated absolute rollback paths
onto another account.

The checked-in pins used by that guide are:

| Tool | Exact project contract | Owning file |
|---|---|---|
| Godot editor and templates | `4.7.1.stable.official` | `.godot-version` |
| native Rust | `1.97.1`, plus `rustfmt`, `clippy`, and the six declared desktop targets | `rust/rust-toolchain.toml` |
| Web Rust | `nightly-2026-05-25`, `rust-src`, `wasm32-unknown-emscripten` | `rust/build-wasm.sh` |
| Emscripten | emsdk `4.0.20` | `rust/build-wasm.sh` |
| gdtoolkit | `4.*` | `README.md`, checked by `ci/pipeline.sh` |
| optional editor bridge | `@satelliteoflove/godot-mcp@4.1.0` with Node 20+ | `.mcp.json`, `tools/setup-mcp.sh` |

On 2026-08-24 the guide's clean source baseline
`d6285b0bba84dd29846a9613c2e8081191e46cfd` passed the 19-class bootstrap,
568 Rust tests, 33 gdUnit suites / 361 cases, the full wasm/Web export and two
Chromium render smokes, and the Linux x86_64 export. The Linux output was the
embedded game executable plus `libunseeing_core.so`, with no loose `.pck`.
Those are dated observations, not replacement constants; the checked-in files
above remain authoritative.

## 4. Running the game

```sh
tools/run_game.sh                                  # full screen, as it ships
tools/run_game.sh --windowed                       # 1280x720
tools/run_game.sh --windowed 1920x1080 --seed 1    # reproducible
tools/run_game.sh --skip-build --scene res://scenes/level_02.tscn
tools/run_game.sh -- --headless --quit-after 120   # anything after -- is Godot's
```

```powershell
.\tools\run_game.cmd --windowed
```

Windows accepts both spellings — `--windowed` and `-Windowed`, `--skip-build`
and `-SkipBuild`. The .ps1 declares no parameters of its own and parses its
arguments by hand, because PowerShell resolves a leading `--` the same as `-`:
a declared `-Scene` parameter swallows `--scene`, and `--scene --demo` then dies
with "Missing an argument for parameter 'Scene'" before the script runs a line.

It plays the world, never the editor. `--windowed` exists because the project
boots full screen and Godot's own window flags lose to the project setting; the
tool writes `game/override.cfg`, removes it however the run ends including HUP,
and refuses to start if one already exists rather than destroying whoever owns
it. To author instead of play, open `game/project.godot` in the editor.

## 5. Checking your work

```sh
ci/pipeline.sh              # everything
SKIP_EXPORT=1 ci/pipeline.sh   # checks only, no export templates needed
```

The same script runs locally and in CI. See
[Engineering — Build, Test, Deploy](Engineering-Build-Test-Deploy).

## 6. Optional, for particular jobs only

| For | Install |
|---|---|
| the Godot editor bridge (`tools/setup-mcp.sh`) | Node 20+; the script installs exact godot-mcp 4.1.0 |
| the web smoke test | Chrome or Chromium, and Python 3 |
| the wasm build (`rust/build-wasm.sh`) | emsdk |
| agent plugins (`tools/setup-agents.sh`) | Python 3, and Claude Code or Codex |

`setup-agents.sh` refuses to run beside a competing Superpowers installation,
and `--migrate` removes one — but scope decides what counts. A `user`-scoped
plugin is global and competes. A `local`- or `project`-scoped plugin belongs to
one checkout: if that checkout is this repository it competes, and if it is
another project it cannot load here, so it is reported and left alone rather
than blocking setup or being deleted out from under that project. Each removal
uses the scope the plugin reports, because `--scope user` against a local
install is simply refused by the CLI.

None of these are needed to build, author, or play. The web smoke test refuses
rather than skipping when its browser is missing: it is the only gate that can
catch "the wasm loads and paints nothing", so `SKIP_SMOKE=1` is the way to
decline it deliberately.

## 7. When it will not start

| Symptom | Cause | Fix |
|---|---|---|
| `no Godot 4.7.1.stable.official found` | no editor of the pinned version anywhere the search looks | install it, or `GODOT=/path/to/godot` |
| `… is 4.7.stable.mono.official.…, not the pinned …` | wrong *version*; the flavour is fine | install the pinned version |
| `… reported no version` | a GUI-subsystem Windows editor with no console | use its `_console.exe` sibling |
| `no C linker found` | build tools absent | the message names the package |
| `gdformat/gdlint not found` | gdtoolkit absent | `pipx install "gdtoolkit==4.*"` |
| `the install did not leave a usable rustup` | rustup went to `CARGO_HOME` | it is read now; if it persists, install rustup yourself |
| census verdict mismatch | a registered class was added or removed | update `ci/engine_class_count` if deliberate |

Every one of these is exit 2 — an environment problem, not a code problem. Exit
1 means the build, the census, or a test actually failed.
