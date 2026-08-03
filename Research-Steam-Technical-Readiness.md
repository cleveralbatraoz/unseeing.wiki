# Steam — technical requirements and project readiness

*Research date: 2026-08-03. Technical scope only (no legal/marketing/fees).
All load-bearing claims verified against Valve's partner documentation, SDK
release notes, and maintained tooling repos; one claim was refined during
verification, none overturned.*

## Verdict

**The stack is already sufficient for a Steam release; the minimum technical
bar is low, and the remaining gaps are ordinary desktop-UX polish, not
architecture.**

## The minimum technical bar

- **steamcmd + two small VDF scripts** (app build + depot build), at least one
  launch option per claimed OS.
- **One-time build review** (3–5 business days) checking exactly: the game
  launches on every claimed OS, every store-page feature checkbox exists in
  the build, and in-game purchases (if any) use Steam Wallet. After approval,
  updates ship without re-review.
- **Steamworks API integration is never required to ship** (Valve's wording).
- The **DRM wrapper is optional — avoid it**: it rewrites the executable and
  is known to break Godot binaries with embedded PCKs. DRM-free upload is
  fully allowed.
- Upload automates headlessly from Linux CI: the SDK ships `builder_linux`
  steamcmd; Valve documents the CI flow (one interactive Steam Guard login,
  then preserve `config/config.vdf` for token login — tokens can expire, so
  budget occasional re-login/secret rotation). `game-ci/steam-deploy` v3 is
  maintained. CI can auto-push and set-live **beta** branches; promoting the
  **default** branch is always a manual 2FA click, by design.
- **steamcmd is x86_64-only on Linux** — a consideration when choosing CI
  hardware.

## Depot layout for this project

| Depot | Contents | Note |
|---|---|---|
| Windows | x86_64 build | **No Windows ARM64 depots exist on Steam** (arch field is 32/64 only; no win-arm64 Steamworks redistributable). Windows-on-ARM players run x86_64 under Prism emulation. The project's arm64 export ships only outside Steam. |
| macOS | Universal 2 `.app` | One depot, no arch split — the universal binary is the arch mechanism. Launch option points at the bundle; Apple Silicon picks the arm64 slice. **Never upload the mac depot from Windows steamcmd** (strips exec bits/symlinks). |
| Linux (optional) | x86_64 build | See the Linux research page — nearly free, and Valve tests a native Linux build by default when present. |

## macOS specifics

- **Notarization is documented but not enforced for Steam distribution**:
  Steam's downloader sets no quarantine attribute, so Gatekeeper never
  evaluates the app. The ad-hoc-signed universal .app straight from Godot's
  exporter is shippable on Steam (ad-hoc is the mandatory minimum on Apple
  Silicon). Notarization only matters outside Steam.
- If linking the Steamworks SDK: enable hardened-runtime entitlements
  `com.apple.security.cs.disable-library-validation` and
  `com.apple.security.cs.allow-dyld-environment-variables` (checkboxes in
  Godot's export dialog); app-sandbox off.
- Steam client is native Apple Silicon since June 2025; Apple's Rosetta sunset
  (macOS 27/28) makes the universal-binary policy exactly right.
- Unknown worth an early smoke test: the overlay under Godot's Metal/Vulkan
  renderers on macOS.

## Steamworks integration, if ever wanted

Nothing requires code: the overlay auto-injects into Steam-launched processes
(confirmed working with Godot 4's Vulkan renderer when launched from the
client — it only fails from the editor, which is expected behavior), cloud
saves come free via Auto-Cloud path configuration, and Steam Input feeds Godot
a plain Xbox pad. Only achievements/rich presence need API linkage. The right
path for this codebase: the maintained **`steamworks` Rust crate (0.13.1,
SDK 1.64)** behind a non-wasm cargo feature in the single Rust crate —
preserving the one-extension law. GodotSteam (4.21, alive) would be a second
GDExtension with documented web-export friction; skip it.

## Steam Deck

- **One categorical Deck Verified blocker: full controller support** (matching
  glyphs, controller-complete defaults). A keyboard/mouse game caps at
  "Playable". The other gates (1280×800, font legibility, 30 fps) are trivial
  for a thin-outline B/W game.
- Valve tests a native Linux build by default if present; Windows-under-Proton
  is the fallback. For native: target Steam Linux Runtime 4 (glibc 2.41,
  now recommended over sniper); a glibc-pinned gdext `.so` needs no Valve
  container build.
- **Sound-critical flag**: Godot 4.7 has no native PipeWire driver (PR open);
  Deck audio flows through pipewire-pulse with ~20–40 ms server-governed
  latency Godot cannot tune. For a game whose core mechanic is echo timing,
  measure on real Deck hardware before promising support.

## Readiness gap (repo inventory, 2026-08-03)

**Must-haves for a first Steam build**: crash-free launch of the two depots on
clean Windows / macOS 12+ machines; honest store metadata (no
controller-support checkbox — input today is keyboard/mouse only); the
depot/launch VDFs.

**Absent but non-blocking, in recommended order**:

1. `user://` saves + settings persistence (also unlocks zero-code Auto-Cloud).
2. Fullscreen/windowed toggle.
3. Gamepad support (the Deck Verified path).
4. Pause/quit menu (Godot's default `auto_accept_quit` already gives clean
   window-close exit; explicit `WM_CLOSE_REQUEST` handling becomes necessary
   once saves exist).

## Key sources

- <https://partner.steamgames.com/doc/sdk/uploading>
- <https://partner.steamgames.com/doc/steamdeck/compat>
- <https://github.com/game-ci/steam-deploy>
- <https://github.com/Noxime/steamworks-rs> ·
  <https://github.com/GodotSteam/GodotSteam>
- <https://github.com/godotengine/godot/issues/73532> (overlay from editor)
- <https://github.com/godotengine/godot-proposals/issues/10723> /
  <https://github.com/godotengine/godot/pull/111056> (PipeWire driver)
