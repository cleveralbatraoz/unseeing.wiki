# Linux as the CI/CD server — feasibility and shipping assessment

*Research date: 2026-08-03. All 24 load-bearing claims across six research
angles were independently confirmed against primary sources (GitHub release
asset lists, rustup channel manifests, emsdk download probes, official docs).*

## Verdict

**A Linux machine (x86_64 or arm64, ≥8 GB RAM / 4 cores) can natively run the
entire pipeline and produce every shipping artifact except final signed macOS
exports. No VMs anywhere.** If Steam is a future goal, prefer x86_64 hardware
(steamcmd is x86_64-only).

## What a Linux CI box does natively

### The whole existing pipeline — already proven

`ci/pipeline.sh` runs end-to-end on the production Linux droplet today:
headless boot, gdUnit4, gdformat/gdlint, web export, compression,
headless-Chrome smoke. The droplet's only limitation is 1.8 GB RAM (godot-core
compilation OOMs) — hardware, not OS. The proven-comfortable spec is a
4 vCPU / 16 GB runner (gdext's own CI and real gdext game projects use stock
ubuntu-24.04); the defensible self-hosted floor is 8 GB / 4 cores. A capable
box runs the Rust gates and wasm build natively, retiring the macOS
cross-seeding in `deploy.sh` entirely.

### The wasm recipe is host-agnostic

The exact pins — nightly-2026-05-25 and emsdk 4.0.20 — have official builds
for Linux x86_64 **and** arm64 (verified by direct download probe of the
rustup channel manifest and emsdk release URLs). gdext's own upstream CI
builds wasm on ubuntu-24.04; Linux is this recipe's reference platform.
Caveat: re-verify emsdk arm64 prebuilts on any emsdk bump — not every release
has them.

### Windows exports fully from Linux — recent but real

Two changes made this practical:

- **gdext ≥ 0.5.0** fixed host-OS bindings dispatch
  ([PR #1479](https://github.com/godot-rust/gdext/pull/1479), Jan 2026) — before
  it, any non-Windows→Windows cross build failed at compile time.
- **Godot ≥ 4.5** embeds Windows icon/version metadata natively — the old
  rcedit + wine dependency is gone from the exporter.

`cargo-xwin` (maintained, v0.23.0 Jun 2026) builds both MSVC DLLs — x86_64 and
aarch64 — from Linux; one XWIN cache serves both arches. Requires accepting
Microsoft's SDK license. **arm64 has no MinGW path** — xwin/MSVC is mandatory
there. Windows arm64 export templates are official since Godot 4.3. Caveat: no
published post-fix xwin+gdext end-to-end report exists, so the first CI run
needs a real-Windows (or wine) smoke test.

### macOS artifacts, mostly — but don't ship them from Linux

`cargo-zigbuild` produces the universal dylib from Linux with **no Apple SDK**
(the crate links zero Apple frameworks; zig ships its own libSystem stubs).
Godot exports the Universal 2 .app as a ZIP from Linux and has built-in
rcodesign integration for signing/notarization (only DMG packing is
macOS-bound — `hdiutil`). **Not recommended for shipping**: a Linux box can
never execute the mac dylib it built; rcodesign releases have stalled
(0.29.0, Nov 2024); no one has demonstrated a zigbuild gdext dylib passing
notarization. **The sane split: Linux CI owns everything except final signed
macOS exports, which stay on a Mac.** Ad-hoc distribution outside a store is
effectively dead since macOS 15 removed the right-click Gatekeeper bypass.

### `--write-movie` needs a virtual display

`--headless` disables rendering entirely (the offscreen proposal
[godot-proposals#5790](https://github.com/godotengine/godot-proposals/issues/5790)
is still open). The working recipe — the same one Godot's own CI uses on
GPU-less runners:

```sh
LIBGL_ALWAYS_SOFTWARE=1 dbus-run-session xvfb-run -a \
  godot --write-movie out.avi --fixed-fps 30 --disable-vsync \
        --audio-driver Dummy --path game
```

The project pins `gl_compatibility`, so plain llvmpipe suffices (no Vulkan
stack). Gotchas: AccessKit aborts without a session D-Bus (hence
`dbus-run-session`); expect ~3–4× real-time rendering.

### arm64 host notes

Official Godot linux.arm64 editors since 4.2; arm64 nightly + emsdk verified.
Two adjustments: use Chromium (Google ships no linux-arm64 Chrome; the smoke
script's `CHROME=` override handles it), and add a linux arm64 key + a
natively built aarch64 `.so` to the `.gdextension`.

## Linux as a shipping target: nearly free

The Linux `.so` is already built and headless-tested on Linux every deploy.
Missing: an export preset, arm64 keys, and one deliberate pin — Godot 4.7's
official templates have a **glibc 2.28 floor** (buildroot SDK), so pin
zigbuild targets explicitly (`x86_64-unknown-linux-gnu.2.28`); today the
unsuffixed build inherits zig's 2.28 default silently. That binary satisfies
Steam's runtimes, itch.io, and any 2020+ distro. musl/static is a dead end for
a GDExtension cdylib.

Field data says Linux users are net free QA: ΔV: Rings of Saturn (a Godot
game) saw ~38% of bug reports from 5.8% of sales — with only 3 Linux-specific
bugs among ~400 Linux-originated reports.

**Forward-looking gotcha**: Godot 4.8-era templates move to glibc 2.34, which
exceeds Steam's sniper runtime (2.31) and forces Steam Linux Runtime 4 —
re-check at the next engine upgrade.

**Recommendation**: ship Linux unofficially now; promote to official if/when
the game reaches Steam.

## Key sources

- <https://github.com/godotengine/godot-builds/releases/tag/4.7.1-stable>
- <https://github.com/godot-rust/gdext/pull/1479> ·
  <https://github.com/rust-cross/cargo-xwin> ·
  <https://github.com/rust-cross/cargo-zigbuild>
- <https://github.com/godotengine/godot-proposals/issues/5790>
- <https://github.com/indygreg/apple-platform-rs> (rcodesign)
- <https://pypi.org/project/gdtoolkit/> ·
  <https://github.com/MikeSchulze/gdUnit4-action>
