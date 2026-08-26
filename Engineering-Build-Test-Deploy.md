# Engineering — Build, Test, Deploy

The parts that are not the game but will cost you a day if you learn them by
running into them.

Sources of truth: `ci/pipeline.sh` (the single gate),
`.github/workflows/test.yml` (deploy), `ci/run_agent_tooling_self_test.sh`,
`rust/rust-toolchain.toml`, `rust/build-wasm.sh`, `.godot-version`,
`tools/lib/engine.sh`, `ci/gdunit4.lock`, `ci/superpowers.lock`,
`ci/engine_class_count`, `test/`.

Installing the tools this page assumes is
[Engineering — Setup](Engineering-Setup).

---

## 1. Toolchains, and why there are two

| pinned in | channel | used for |
|---|---|---|
| `rust/rust-toolchain.toml` | **stable** (1.97.1) | every native build, test, clippy run — laptop, droplet and CI compile with the identical compiler |
| `rust/build-wasm.sh` | **nightly-2026-05-25** | wasm **only** — gdext's web build needs `-Zbuild-std` and `-Zemscripten-wasm-eh`, both nightly-only |

**Never promote that nightly into `rust-toolchain.toml`.** It would put
desktop and CI on a moving compiler and forfeit the reproducibility the
stable pin exists for. Never advance the nightly without testing the wasm
build: the wasm-EH flag is the known trap.

Also pinned in `rust/build-wasm.sh`: emsdk **4.0.20** (it must match the Godot
build) and the link flags that must match Godot's Web export settings. Godot
itself is `4.7.1.stable.official` in `.godot-version`; `ci/pipeline.sh` refuses
a mismatched binary.

**Only ONE Rust GDExtension can live in a wasm export.** Every native system
joins the single crate. This is a gdext limitation, not a preference.

Architecture independence is a requirement: no arch-specific code paths or
intrinsics. The core builds for x86_64 + aarch64 on every desktop platform,
plus wasm32.

## 2. The gate — `ci/pipeline.sh`

One script, pure POSIX sh, same on a laptop, the droplet, or cloud CI.

It opens with two refusals that cost nothing and are fatal, so neither is
allowed to be discovered after minutes of work:

- **the engine gate** — `tools/lib/engine.sh` selects the editor that satisfies
  `.godot-version`, and `GODOT` is handed down to every child script so nothing
  below re-discovers a binary of its own.
- **gdformat/gdlint present** — this used to be checked after the whole Rust
  gate, which meant paying `cargo fmt` + clippy + the test suite + a release
  build to be told a two-millisecond precondition was missing. Worse, the
  hygiene suite below drives the pre-commit hook, which refuses without them,
  and then attributed that refusal to whichever guard it was exercising: twenty
  confident failures, none naming the missing tool.

Stages in order:

1. **repository hygiene** (`test/repo_hygiene.sh`) — cheapest gate, no Godot
   and no network, so a stray export binary fails in milliseconds. It also
   owns the **canonicalize mirror**: `determinism_probe.gd` and
   `restore_probe.gd` each carry a copy of the vector-decomposing
   `canonicalize()` walk, and two probes that hash a snapshot differently
   print two numbers that do not mean the same thing — so the blocks
   between their `# canonicalize-mirror: BEGIN/END` markers are diffed and
   any drift fails here, on every invocation, without a Godot runtime.
2. **self-tests for the gates further down** —
   `test/ci_agent_tooling_gate_test.sh`, `test/ci_boot_error_gate.sh`,
   `test/ci_gdscript_lint_scope.sh`, `test/ci_gdunit_gate.sh`,
   `test/engine_select_test.sh`, `test/engine_callers_test.sh`,
   `test/digest_test.sh`, `test/run_game_test.sh`,
   `test/macos_universal_test.sh`, `test/bootstrap_posix_test.sh` and — where
   `pwsh` exists — `test/bootstrap_windows_test.ps1`. Pure shell, no Godot, so
   they sit up here with the other cheap invariant checks rather than after
   minutes of Rust and export work.

   A full contributor checkout also runs `test/setup_agents_test.sh` through
   `ci/run_agent_tooling_self_test.sh`. A production `git archive` contains
   neither `.gitmodules`, `tools/setup-agents.sh`, nor that checkout-only test;
   the same gate then emits an explicit skip. `test/deployment_archive_test.sh`
   creates the exact archive and proves that split, so developer tooling can
   neither disappear silently from a checkout nor become a runtime dependency.

   Three of these are newer than the rest and worth naming.
   `engine_select_test` runs discovery for real against fixture engines whose
   `--version` answer is the only thing distinguishing them — before it existed,
   every suite and CI itself handed the scripts an explicit editor, so the
   candidate list was a surviving mutation on every platform.
   `engine_callers_test` then asks each of the eleven callers both questions:
   refuse a mismatched engine without running it, and actually proceed on a
   matching one. The second is what stops the first from passing vacuously.
   `macos_universal_test` was written, committed, and then run by nothing at
   all until it was wired in here.
3. **vendored gdUnit4 integrity** (`ci/vendor-gdunit4.sh verify`) — the test
   bench is third-party code nothing else in the pipeline would notice
   drifting.
4. **rust gates** — `cargo fmt --check`, `cargo clippy --all-targets -D
   warnings`, `cargo test`, `cargo build --release`.
5. **gdscript format + lint** — `gdformat --check` and `gdlint` over
   `game/scripts` and `game/tests`.
6. **import + headless boot check** — greps the log for `SCRIPT ERROR`,
   `SHADER ERROR`, `Parse Error`, `ERROR: Failed to`.
7. **unit tests** — gdUnit4 headless CLI over `game/tests`.
8. **determinism probe** (`tools/determinism_probe.sh`) — two seeded
   (`UNSEEING_SEED=1`) headless boots of the real main scene under
   `--fixed-fps 60`, 240 frames each; both must print the identical md5 of
   the canonicalized full-precision snapshot JSON
   (`game/tests/probe/determinism_probe.gd`). A missing hash line is a
   failure, never a pass. See
   [Debugging §9](Engineering-Debugging-and-Observability) for what the
   hash covers and the vector pretty-print trap it had to dodge.
9. **restore probe** (`tools/restore_probe.sh`) — the omission detector,
   run directly after the determinism probe because it rides on it. Two
   seeded `--fixed-fps 60` boots of the real main scene
   (`game/tests/probe/restore_probe.gd`): the **capture** leg lives 180
   frames, writes a capture blob to a temp file, lives 240 more and prints
   `RESTORE_HASH=`; the **restore** leg boots fresh, applies that blob at
   frame 1, lives the same 240 and prints its own. The two must match.
10. **editor-mode probe** (`tools/probe_editor_slabs.sh`) — the slab law's
    other half, and the last stage a `SKIP_EXPORT=1` run reaches.
11. wasm build → strict web export → precompression → **browser smoke test**
    (headless-Chrome DevTools probes, `test/web_smoke.sh`) → atomic deploy →
    **HTTPS byte-verify**.

**What a restore-probe failure means, and what it never means.** The gate
compares two histories, so a mismatch says some state that influences the
future either did not reach the blob or did not come back out of it — a
genuine **omission** — or, failing that, a **physics-reproducibility
finding**: two runs of the same build no longer agree. Both are real bugs
in this project. Debug it with
[Debugging §12](Engineering-Debugging-and-Observability), localize the
field with `first_divergence`, and fix the missing state; **never widen the
gate.** The unit suites cannot stand in for it — round-trip hashing proves
serialization and is structurally blind to a field absent from *both*
sides, which is exactly the class this stage exists to reach.

**A missing hash is a failure, never a pass.** Both legs are read through
`grep '^RESTORE_HASH='`, and the script fails when either side is empty:
the probe exits 2 with no hash line on any refusal — an unseeded run, a
refused capture, an unreadable blob, a refused restore — and a restore that
gave up partway through has left the world half-written by design, so
hashing it would be hashing a world nothing ever lived in.

The blob is a temp file deleted on exit. **`KEEP_BLOB=1` keeps it and
prints its path instead** (`tools/restore_probe.sh`), which is how a
divergence caught in CI gets pulled back and post-mortemed rather than
re-run blind. Default behaviour is unchanged.

Useful env knobs: `SKIP_EXPORT=1` (checks only — the fast loop),
`SKIP_SMOKE=1`, `GODOT=`, `PREBUILT_RUST=1`, `DEPLOY_DIR`, `CHECK_URL`.

### Observed Debian baseline, not a new gate

The audited `hp-local` setup at source
`d6285b0bba84dd29846a9613c2e8081191e46cfd` ran all four commands below once
with status 0 on 2026-08-24:

| command | observed result |
|---|---|
| `CARGO_BUILD_JOBS=4 tools/bootstrap.sh` | 19 registered-class checks; `bootstrap: OK` |
| `CARGO_BUILD_JOBS=4 SKIP_EXPORT=1 ci/pipeline.sh` | 568 Rust tests; 33 gdUnit suites / 361 cases; `ci: OK` |
| `CARGO_BUILD_JOBS=4 ci/pipeline.sh` | wasm and Web export, precompression, and two Chromium smoke passes; `ci: OK` |
| `CARGO_BUILD_JOBS=4 tools/export_linux.sh "Linux x86_64" build/linux/unseeing` | runnable embedded Linux executable plus adjacent `libunseeing_core.so`, no loose `.pck`; `export-linux: OK` |

The exact commands, installed versions, durations, artifact hashes, generated
paths, rollback limits, and retained evidence are in
`docs/hp-local-development-setup.md`. Build output and reports remain ignored
and must not be committed. This game-build evidence is independent of the
2026-08-26 Godot MCP check, which intentionally proved only the editor bridge
and did not start or drive the runtime game.

### Reading a failure

**Read the exit code and the source-derived case count.** gdUnit4 itself has
two output holes that `ci/run_gdunit.sh` now closes:

1. **A suite that fails to PARSE does not fail the gate.** gdUnit4 reports
   *"No test cases found"* and exits **0**. On `ci/pipeline.sh`'s
   `-a tests` run, a suite that stops compiling is silently skipped and the
   pipeline goes green. Only the case count betrays it — which is a vacuous
   pass in the project's primary test gate.
2. **The Statistics line prints a green `PASSED` even when it carries
   failures.** The word is not conditioned on the numbers beside it.

The adapter counts `func test_` declarations in every authored `*_test.gd`
suite before launch, then requires exactly one zero-error terminal summary
and exact executed-suite and executed-case ratios. The current tree derives
**328 cases across 31 suites**; those numbers are observations, not constants
to maintain. If a suite stops parsing or a case is skipped, the runner rejects
the mismatch instead of trusting gdUnit4's green wording.

gdUnit's exit codes are not just pass/fail:

| exit | meaning |
|---|---|
| 0 | green |
| 100 | test failures — read `game/reports/report_N/results.xml` |
| 101 | **orphans**: a test allocated a Godot object and never freed it. Wrap it in `auto_free(...)`. |
| 105 | script errors during discovery — usually a **GDScript parse error** treated as an error |
| 134 / signal 11 | a crash, very often the engine falling over *after* a parse error. Look above the backtrace for `Parse Error` before chasing memory. |

A parse error that will bite you repeatedly: reading a `Dictionary` value
straight into a typed parameter. `_depth(d["box"], …)` fails with *"the
argument requires the subtype AABB but the supertype Variant was
provided"*. Bind it to a typed local first.

Another: GDScript is statically checked against the **declared** type. The
sound-source and solid abstractions are Rust *traits*, so gdext publishes no
common GDScript base class. A suite must either cast to the concrete class
or read the shared surface by name (`source.get("data_mat")`).

## 3. Tests

- **Rust pure modules** — `cargo test`, no Godot runtime. This is where every
  law is pinned. The current tree runs 462 cases.
- **gdUnit4 suites** (`game/tests/`) — engine-level: node behaviour, scene
  invariants, cross-language shader contracts. The source census currently
  derives 31 suites and 328 cases.
- **Shader contracts** — `data_skins_test.gd` and `shader_contract_test.gd`
  read the shader **sources as text** and assert the GLSL matches its Rust
  reference line by line. The sight math lives in three places at once and
  none of them can see another break. **A text pin is only as good as the
  substrings it names**, and is structurally blind to *inserted* GLSL — see
  [Debugging and Observability §1](Engineering-Debugging-and-Observability)
  for exactly what it does not cover, and why no gate here asserts that the
  shaders are *correct*.
- **Debug observability** (`observer_test.gd`, 34 cases; the `explain_ray`
  pin in `data_skins_test.gd`) — the `WaveObserver` state layer, driven
  headless. Snapshot and Explain need no GPU, which is why they are in the
  gate at all; the pixel digest is not built.
  See [Debugging and Observability](Engineering-Debugging-and-Observability).
- **Reproduction** (`restore_test.gd`, 18 cases; `restore_transaction_test.gd`,
  8) — capture's totality and refusals, the JSON round trip and the
  parser's named rejections, then the restore transaction and its
  post-restore proof. These prove *serialization and writing*; the
  **restore probe** stage above is the only thing that can catch an
  omission.
- **Browser smoke** (`test/`) — headless-Chrome DevTools probes against the
  real web export. This is the **only** place every shader in the game
  actually compiles and executes (SwiftShader, via
  `--enable-unsafe-swiftshader`). Three assertions, in order:
  1. the loader overlay went away and at least 40 pixels are brighter than
     24 (the probe fails on `lit < 40`, so exactly 40 passes) — the
     "wasm builds fine, renders nothing" catch;
  2. the second capture, taken after reloading with `&gprobe` (which tells
     `main.gd` to hide its post quad), really IS the data pass and not the
     composite. `hearing_post.gdshader` builds every pixel from
     `vec3(scalar)` terms, so R and G are equal in every composited pixel;
     `pack_data` writes reveal into R and the label into G, so they differ.
     The gate demands at least one non-black pixel in eight with `g != r`.
     Measured on this gate: the data pass splits 47%–99.9%, the composite
     exactly 0 of 21365. Without it, a broken `?gprobe` hide would
     screenshot the composite and pass — the composite's void term lights
     every pixel, so the G-level count below is guaranteed to succeed there;
  3. that G carries more than one quantized level, which is the only
     outside-the-engine proof that `CUSTOM0` binds to G on wasm at all.

  It still says nothing about whether what rendered is *right*. One useful
  by-product of (2): the G bytes it reads back show the channel round-trips
  essentially linearly on the web path — 0.25 → byte 64, 0.33 → 84,
  0.34 → 87, 0.43 → 110, 0.90 → 229, i.e. `byte ≈ 255 × label` within a
  byte, with no sRGB encode visible end to end. That sits awkwardly beside
  the label band's stated rationale on
  [Rendering](Mechanics-Rendering) — an sRGB round trip that crushes below
  ≈0.027 — and the two are not reconciled; see the note there.

  `web_probe.py`'s own `decode_png` has a `--selftest` preflight (14 cases,
  run before Chrome is paid for): every filter type, both row edges, the
  Paeth branch table, and — the combination real captures hit — Average and
  Paeth at THREE channels, where the neighbour is `channels` bytes back
  rather than one. Every expected byte is hand-derived from the spec
  recurrence, never from `decode_png`.
- **Visual** — movie-maker frame rendering (`godot --write-movie`, under
  `caffeinate -dis` on macOS).
- **The rendered occlusion probe is the only pixel-reading gate for wall
  occlusion, and it is not in CI.** Every automated occlusion test asserts
  either a **crossing count** in Rust (`sight.rs`, `observe/ray.rs`) or a
  **substring of shader source** (`shader_contract_test.gd`,
  `data_skins_test.gd`) — neither can see what a fragment shader actually
  paints. Only `game/tests/probe/occlusion_probe.gd` reads real rendered
  pixels, and `tools/probe_visibility.sh` deliberately excludes it from
  every automated run because a headless boot renders nothing to read; it
  is windowed and must be run by a human. Anyone changing the reveal law
  (`sight::reveal_visibility` / `source_reveal_vis`) or a shell's wall cut
  (`hearing_post.gdshader`) must run that probe by hand before trusting the
  change. The 2026-08-14 walls-stop-source-waves branch is the measured
  case for why: the fan lit the spawn room straight through the `Divider`
  wall while every cargo test, every gdUnit4 suite, and `./ci/pipeline.sh`
  stayed green.

  `tools/probe_visibility.sh` runs **three** scenes now, and the first two
  are measurements of the platform rather than assertions about the game:

  - **`channel_probe`** — how many levels the screen texture actually
    preserves per channel. **1024** (RGB10_A2), measured as a worst case
    across seventeen bases. The project had two contradictory stories about
    this and it is load-bearing: at 8 bits the B-channel reconstruction
    guard is broken four times over. See
    [Rendering](Mechanics-Rendering) for the derivation.
  - **`depth_texture_probe`** — whether `hint_depth_texture` is usable here.
    It **is**: real reversed-Z depth, 0.0158 at three metres against an
    analytic 0.01585; an always-on-top fragment reads back at 1.0000 against
    a band floor of 0.9990; and declaring it beside `hint_screen_texture`
    costs the screen read nothing. The standing claim that it was unreliable
    in Compatibility was wrong about the desktop, and remains unmeasured on
    WebGL2.
  - **`occlusion_probe`** — the game's own pixels, below.

  Current evidence, measured 2026-08-18 on Mesa / Linux / Godot 4.7.1 (AMD
  Radeon, Compatibility), **10 checks, PASS reproduced across a cold and a
  warm boot**:

  | check | reading | bound |
  |---|---|---|
  | fan lifts the divider's FAR face | 0.000 | < 0.02 |
  | the same voice lifts its OWN face | 0.373–0.396 | > 0.05 |
  | fan's SHELL lifts the walled image | 0.000 | < 0.02 |
  | the same shell inside the fan's OWN room | 0.306–0.322 | > 0.05 |
  | tap lights its own struck face | 0.780–0.792 | > 0.15 |
  | tap flares the fan's outline behind the wall | 0.000 of its own image | < 0.10 |
  | tap's reveal (with echoes) reaches the fan | 0.000–0.020 of its own image | < 0.10 |
  | the fan's own body, ABSOLUTE, through one wall | 0.192–0.196 | 0.13 … 0.30 |

  The wall-occluder Y-span change is **pixel-identical** on the shipped map,
  which was its acceptance criterion: every row above reproduces unchanged.

  None of these rows is vacuous, and each was proven so by breaking the law
  it guards. Remove the source-keyed cut from `hearing_post.gdshader` and
  the shell row reads **0.043** against a 0.02 floor. Delete the muffle from
  `data_xray.gdshader` — `source_image(reveal_at(...), u_source_volume,
  1.0)` — and the absolute row reads **0.659** against a 0.30 ceiling,
  which is the hand-derived `0.75 × 0.867` of a source drawn whole through a
  wall.

  **Two of these rows are ratios, and that is deliberate.** The two leak
  checks were absolute deltas until 2026-08-18, and they had silently become
  **unfailable**: when the wall muffle became a multiplier over the whole
  acoustic image rather than a floor under it, every reading on the fan
  shrank by 3.3×, while the hand-derived floors 0.12 and 0.08 stayed where
  they were. The largest delta a full-strength leak could then produce was
  `0.867 × (0.30 − 0.225) = 0.065` — under both floors. A leak check that
  cannot fail is worse than no leak check, and a ratio of the fan's own
  standing image is scale-free and cannot rot that way.

  The **absolute** row exists for the failure the deltas and ratios are all
  blind to by construction: a factor common to both halves cancels, so none
  of them can see a source's standing image vanish or double. It catches an
  instance uniform that never reached the GPU — a renamed constant, a push
  that stopped happening — which no unit test can, because the suites and
  the debug observer read those uniforms back through the *same* names that
  would have been renamed.

  Do **not** cite the older 0.263 / 0.165 / 0.000 readings. All three were
  absolute readings of a *swept* source rather than deltas — the fan's cone
  gate fires before the wall table, so an absolute check reads dark for a
  stretch of every 11.42 s oscillation whatever the wall law grants, and the
  60% spread between those two "old law" numbers is that showing. The 0.263
  run also predates the removal of the `UNSEEING_DEMO` tap. And every one of
  them was taken with the hearing quad hidden, so none could see a shell:
  the shell half of the law was unmeasured on any GPU until 2026-08-17.

  Three ways this probe can lie, all three now guarded in it and worth
  knowing before trusting a green run: `_peak_r` clamps an off-screen sample
  to the black border (the aim is re-applied every frame, because the player
  rewrites its own camera rotation each tick and a single `look_at` drifts);
  a reading of a swept source must outlast its sweep; and a delta is honest
  only if the world holds still between its halves — so the hero never moves
  inside one, since a teleport emits a footstep, and the level's creatures
  are silenced for the run.

  The sweep window is a **duration on the simulated clock**
  (`SWEEP_SECONDS = 12.0`), never a frame count, and the hero's **pose** is
  re-applied every sampled frame alongside their aim. Both were learned the
  same way. The fan's head oscillates as `sin(t × 0.55)`, a period of
  11.42 s, so any window shorter than that can land wholly in a phase where
  the beam points elsewhere: as 200 frames (≈3.3 s at 60 fps) a POSITIVE
  control read **0.000** on one boot and 0.322 and 0.310 on the next two,
  and the probe's own frame rate is set by the full-framebuffer readback it
  performs every frame, so a fixed frame count is a different slice of the
  sweep on every machine. Widening it to a real 12 s then exposed the
  second half: the hero is a `CharacterBody3D` running its own physics, and
  over a window that long it drifts out from under the sample points
  entirely — holding only the aim left the tap control reading 0.000 and the
  fan's body 0.000 while an outline point saturated at 1.000.

Every behaviour change starts with a test. Each commit is green: the test
and the code that makes it pass land together.

## 4. Vendored gdUnit4 — never a submodule

Godot resolves addons as project resources, so the framework must live in
the tree (`game/addons/`). It is **not** a submodule: upstream ships no
`.uid` sidecars, Godot mints hundreds on import, and inside a submodule they
are permanently dirty and uncommittable.

The copy is pinned by `ci/gdunit4.lock` (repo, tag, commit, and two
fingerprints — upstream's shipped source and our resulting tree, executable
bits included). `ci/vendor-gdunit4.sh update <tag>` is the only sanctioned
way to change it; `verify` runs on every build. The pre-commit hook
deliberately skips `game/addons/`.

**In-editor self-updaters stay off** (`game/project.godot`). gdUnit4's would
poll GitHub on project open and, on one click, delete the addon and unpack
an unreviewed release over it.

## 5. Binary assets: keep them out

The repo is source-only — the perception laws *are* an asset budget of zero.
As of the 2026-08-04 audit the whole tracked binary payload is 10 PNGs /
700 KB, every one at exactly one revision, none of it reaching a shipped
artifact.

- **Never commit build output**: exports, `.pck`, `.wasm`, `target/`,
  `--write-movie` frames, reports. `.githooks/pre-commit` rejects any staged
  file over 5 MiB (`ALLOW_BIG=1` to override deliberately).
- **Do commit** `.import` and `.uid` sidecars — Godot's docs require it.
- **git-lfs is rejected, not deferred.** The deploy pushes to a *bare* repo
  whose post-receive hook does `git archive | tar -x`; with no filter
  configured it would ship 130-byte pointer files and fail silently. Same
  verdict for git-annex, DVC and external object storage.
- Reopen only on a real trigger: a single file over ~50 MiB, `size-pack`
  over ~500 MB, or **any binary reaching its 5th revision**.

The same archive boundary excludes `.gitmodules`, `tools/superpowers`,
`tools/setup-agents.sh`, and `test/setup_agents_test.sh`. `.gitattributes`
owns those omissions; `test/deployment_archive_test.sh` proves the composed
archive rather than testing the patterns in isolation.

## 6. Deploy

Deploy is automatic: `.github/workflows/test.yml`'s `deploy` job ships the
web build to GitHub Pages on every push to `main`, live at
`https://cleveralbatraoz.github.io/unseeing/`. There is no separate manual
deploy step, no droplet, and no `deploy.sh` — the deliberate, human-triggered
gate this project still requires is the decision to merge into `main`, not a
distinct action after it.

The `checks` job (§2) already builds and verifies `game/build/web/` as part
of its normal run; `deploy` consumes that same output via
`actions/upload-pages-artifact` → `actions/deploy-pages`, so nothing is
built twice. Both jobs are gated to `main`+`push` — not because the workflow
says so alone, but because GitHub's own environment protection rules
restrict the `github-pages` environment to the repository's default branch,
full stop, independent of anything this workflow's `if:` conditions say. A
feature branch's push can never reach a real `deploy-pages` call, whatever
the trigger is widened to; the mechanism is provable in CI on any branch
almost to the end, but the live deploy itself only proves out on `main`.

After `deploy-pages` returns, a verify step polls the live page for up to 90
seconds — not a single race-prone `curl`, since GitHub's CDN can lag the
action's own success signal by tens of seconds — comparing what
`https://cleveralbatraoz.github.io/unseeing/` actually serves against
`printf %.9s` of the pushed commit's SHA. The build stamp itself
(`UNSEEING_BUILD='<9-char-sha>'`, baked into `index.html`'s `head_include`
by `ci/pipeline.sh`'s `sed s/__BUILD__/$SHA/g` step) is not new — this is
the same mechanism the droplet-era `deploy.sh` used — but the two sides of
the comparison have to agree on **exactly** 9 characters or the verify can
never pass no matter how correct the actual deploy is: `test.yml`'s
`checks` job passes `BUILD_SHA` explicitly as
`printf %.9s "${{ github.sha }}"`, matching the `deploy` job's own
comparison, because `ci/pipeline.sh`'s fallback (`git rev-parse --short
HEAD`, used only for a hand-run local build with no `BUILD_SHA` set)
produces git's default 7-character abbreviation — a 7-character stamp can
never equal a 9-character comparison string, so this exact mismatch would
have failed every single successful deploy, forever, the first time the
`deploy` job ever got the chance to run for real. It never got that
chance while it was broken: every attempt to prove `deploy` on a feature
branch was rejected earlier, by the environment-protection rule above,
so the bug was caught by review and fixed before the first real
merge-triggered run — not discovered by watching one fail.

The droplet, nginx, and the whole `infra/post-receive` bare-repo hook
mechanism this section used to describe are retired — decommissioned on the
host itself (nginx purged, HTTP/HTTPS ports closed, only SSH and AmneziaVPN
left open) and removed from the repo (`deploy.sh`,
`ci/push_production.sh`, `ci/deploy_host_preflight.sh`, `infra/`, and their
test coverage all deleted) once this mechanism was confirmed live.

## 7. Parallel sessions: one worktree each

Multiple sessions and agents modify this repo at once. **Never work directly
in the shared main checkout.** `git worktree add .claude/worktrees/<task>
-b <task>`, do all work there, land it as small green commits, remove the
worktree when done.

Practical hazard: a shell's working directory persists between commands.
A relative `rm` or `git checkout` meant for the worktree will happily hit
the main checkout. Use absolute paths for anything destructive.

## 8. Movie-maker determinism

Frame-by-frame comparison runs are only meaningful as **warm-boot pairs**
(record a baseline and the candidate under identical conditions); mouse
movement can contaminate a run. And the always-on-top trick must stay a
fragment `DEPTH` write — a vertex `POSITION` override produces full-screen
projective sheets the moment geometry crosses the camera plane.

## 9. The designer engine bundle

Issue #38 asked for a collaborator with no Rust toolchain, no terminal, and
no git to be able to open this project's editor at all. `tools/bootstrap.sh`
/ `.cmd` ([Engineering — Setup §3](Engineering-Setup)) closes that for a
contributor who already has a working shell; it was never meant to, and does
not, serve someone with none of the above.
`.github/workflows/release-engine.yml` closes the remainder: on every push to
`main` (also runnable by hand via `workflow_dispatch`), it builds, verifies,
and publishes a ready-to-open editor bundle for every supported desktop
platform, entirely on GitHub-hosted runners, so the download is always
current with `main`'s HEAD. Full rationale:
`docs/superpowers/specs/2026-08-19-designer-engine-bundle-design.md`.

### Five build jobs, one publish job

| platform | runner | note |
|---|---|---|
| `linux-x86_64` | `ubuntu-24.04` | |
| `linux-arm64` | `ubuntu-24.04-arm` | real ARM64 hardware, not emulation — GitHub's arm64 runner label has already moved once, confirm the current one before trusting this table |
| `windows-x86_64` | `windows-latest` | |
| `windows-arm64` | `windows-11-arm` | real ARM64 hardware |
| `macos-universal` | `macos-latest` | builds the universal binary via the existing `tools/build_macos_core.sh`, unmodified |

All five are confirmed working from real runs, not just written and hoped
to work. Each job's core build step is a plain `cargo build --release` (or,
on Windows, `--release --target <triple>`) except `macos-universal`, which
calls `tools/build_macos_core.sh` as-is — but that script needed one real
addition during verification: a `rustup show` step, run from inside `rust/`,
immediately before invoking it. `build_macos_core.sh` has its own explicit
toolchain pre-check and does not trigger cargo's usual auto-provisioning
from `rust-toolchain.toml` the way the other four jobs' direct `cargo build`
calls do — so on a bare runner it would fail that check before cargo ever
got a chance to install the pinned toolchain itself. `rustup show` forces
the provisioning first. This is the one place the shipped workflow diverges
from the original design.

Landed alongside this workflow, though unrelated to the bundle mechanism
itself: both this file and `test.yml` had their `actions/checkout`,
`actions/cache`, `actions/upload-artifact`, and `actions/download-artifact`
pins bumped off Node-20-era `v4` tags (which triggered a "forced onto Node
24" deprecation warning on every job) to their current Node-24-native
versions (`checkout@v7.0.1`, `cache@v6.1.0`, `upload-artifact@v7.0.1`,
`download-artifact@v8.0.1`).

### The bundle layout, and why it is exactly this

Each build job packages its own already-built library through
`tools/package_engine_bundle.sh <platform-label> <source-library>
<dest-relative-path> <output-zip>` (never building anything itself). The
script does three things:

1. `git archive HEAD -- game | tar -x` — the tracked `game/` tree only, so
   no build output, `.import` cache, or stray local file can leak into a
   designer's bundle. This is also exactly why `game/addons/godot_mcp/`
   must stay untracked ([Engineering — Debug Tooling
   Install](Engineering-Debug-Tooling-Install) §2): this archive boundary
   is unfiltered by `export_presets.cfg`'s own `addons/*` exclusion, which
   only applies to a compiled export.
2. Copies the platform's engine library to `rust/target/<dest-relative-path>`
   — a **sibling** of `game/`, not inside it. This is the fact that makes
   the whole bundle work: `game/unseeing.gdextension` resolves every library
   path as `res://../rust/target/...`, one directory above the Godot project
   root. Ship the library anywhere else and the extracted project opens with
   every native class silently missing. `dest-relative-path` is exactly the
   suffix of that `.gdextension` path for the platform being built — e.g.
   `release/libunseeing_core.so` for Linux, or
   `aarch64-pc-windows-msvc/release/unseeing_core.dll` for Windows arm64.
3. Wraps both under one top-level folder, `unseeing-editor-<platform-label>/`,
   so unzipping never splatters `game/` and `rust/` into whatever directory
   the designer unzipped into — extracting keeps them together as siblings
   inside that one folder, preserving the same relative layout the
   `.gdextension` path depends on.

It also stamps a plain-text `ENGINE_COMMIT` file at the bundle root with
`git rev-parse HEAD` of the checkout that built it, so a bundle's
provenance is always answerable from the extracted files alone.

### Verified before it ships, not after

Before a build job's zip is uploaded as an artifact, it is extracted for
real and driven through the exact two-step headless check
`tools/bootstrap.sh` already runs as its final step: a `--import` pass, then
`-s res://tests/probe/engine_census_probe.gd` — the same census probe, same
hand-written class list, same pass/fail contract, run against the freshly
unzipped bundle rather than a freshly built local tree. A platform whose
census fails never gets uploaded, so a bundle a designer downloads has
already proven its native classes register in a clean unzip, not merely
that the compiler was happy.

### Publish: one rolling prerelease, atomically

A final `publish` job runs only after `needs: [linux-x86_64, linux-arm64,
windows-x86_64, windows-arm64, macos-universal]` all succeed — so publishing
is atomic across all five platforms. This was not just designed that way;
it was confirmed by the first real run, where `macos-universal` failed and
`publish` correctly never ran, leaving no partial or mismatched release
behind. All five bundles are uploaded with `gh release upload --clobber` to
a single tag, `engine-latest`, created once as a **prerelease** — deliberately,
so this rolling, always-changing bundle can never claim the repository's
"Latest release" badge. GitHub reserves that badge for the newest
non-prerelease tag; marking `engine-latest` a prerelease keeps it
permanently out of contention for that badge, whatever tag or tags end up
holding it. There is no history of past bundles by design:
`--clobber` replaces each platform's asset in place, so the download link at
`https://github.com/cleveralbatraoz/unseeing/releases/tag/engine-latest`
always matches whatever is currently on `main`. Real bundle sizes on the
published release run roughly 2.0–3.5 MB per platform.

### What a designer actually does

Download the zip for their platform from that `engine-latest` release page,
extract it, open `<extracted>/game/project.godot` in Godot. No git, no
terminal, no script of any kind — the wrapping folder from
`package_engine_bundle.sh` keeps `game/` and `rust/target/` together exactly
as the `.gdextension` needs them, so this is the entire workflow.

`tools/bootstrap.sh` / `.cmd` are unchanged and remain the separate path for
a contributor who already has a working terminal and wants to build from
source.

## 10. The player release

`.github/workflows/release-game.yml` is the designer bundle's sibling for
the audience on the other side of the screen: on every push to `main` (also
runnable by hand via `workflow_dispatch`), it builds, verifies, and publishes
a **playable, compiled** export for every supported desktop platform — no
`game/` source, no editor, nothing to open in Godot. Same five-platform
matrix and runner table as §9, plus its own `publish` job; the two workflows
share no code, only the pattern.

### Export scripts, one per desktop platform

Each build job calls a small platform script — `tools/export_linux.sh
<preset-name> <export-relative-path>`, `tools/export_windows.sh
<preset-name> <cargo-target-triple> <export-relative-path>`, or the
pre-existing `tools/export_macos.sh` (unchanged, no arguments) — which
builds the release core, exports the named preset from
`game/export_presets.cfg` through Godot's own `--export-release`, then
verifies the artifact that came out rather than trusting the exporter's own
exit code (the same "judged by the artifact, never the log" discipline
`export_macos.sh` already established, because Godot prints the word
"error" in contexts that are not errors). Windows and Linux are genuinely
separate builds with no universal-binary concept; macOS alone produces one
universal binary via the pre-existing `tools/build_macos_core.sh`.

### The zip a player actually gets, and why it's small

Every export.log the scripts write lands as `<OUT_DIR>.log` — a **sibling**
of the directory a build job zips, not inside it — specifically so a
player's download never carries the export script's own diagnostic capture
alongside the game. Linux and Windows presets (`game/export_presets.cfg`,
presets 2–5) also set `binary_format/embed_pck=true`, folding the `.pck`
resource archive into the executable, so a player's zip is exactly two
files: the binary and its native GDExtension library
(`libunseeing_core.so` / `unseeing_core.dll`). Linux binaries additionally
drop the architecture suffix Godot defaults to (`unseeing`, not
`unseeing.x86_64` / `unseeing.arm64`) since each architecture already ships
in its own separately-named zip; Windows and macOS never had that suffix to
begin with. Both `export_linux.sh` and `export_windows.sh` verify no stray
`.pck` survived the embed — mutation-tested by actually flipping
`embed_pck` back to `false` and confirming the guard fires with the exact
`FAILED` line it's meant to raise, not merely written and assumed correct.

**macOS is the one exception, deliberately**: `embed_pck` does not fold
the `.pck` into a macOS `.app` bundle on this Godot version. That is not an
assumption — a matching guard, briefly added to
`tools/check_export_universal.sh`, caught the bundle still carrying
`Unseeing.pck` on the very first real CI run, and was removed again once
the cause was clear. The whole problem the option solves doesn't exist on
macOS anyway, since a macOS export already ships as one double-clickable
`.app` regardless of what sits inside its `Contents/` folder — so
`binary_format/embed_pck` was dropped from the macOS preset rather than
chased further. `tools/check_export_universal.sh` (the same per-file
Mach-O sweep §9 doesn't need on other platforms) verifies the
bundle carries `libunseeing_core.dylib` and that every Mach-O in it is
universal, nothing more.

Code signing is out of scope on every platform for v1; the published
release's own notes warn that macOS Gatekeeper and Windows SmartScreen will
show a first-launch warning.

### A cache bug worth naming: Windows templates on the wrong drive

`windows-x86_64` once failed a real run with "No export template found",
despite its cache-restore step logging "Cache restored successfully"
against the exact same archive `windows-arm64` had just restored
successfully. Root cause: the templates cache lived under
`~/AppData/Roaming/Godot`, and `actions/cache` bakes **absolute** paths into
its tarball at save time. GitHub's Windows runner fleet doesn't put `$HOME`
on the same drive on every runner instance — a cache saved by a C:-homed
runner silently restores its files onto C: even when the job doing the
restoring actually has `$HOME` on D:, landing the templates nowhere Godot
looks, with no error from `actions/cache` itself. Both Windows jobs now
cache export templates workspace-relative (`godot-templates/`, the same
pattern the Godot binary's own cache already used without issue) and add an
unconditional step, every run, that copies from there into Godot's real
user-data path using that job's own `$APPDATA`. A workspace-relative path
is never ambiguous about which drive it means; a path under `~` on Windows
can be.

### Publish: the same rolling-release shape as the designer bundle

A `publish` job runs only after all five build jobs succeed, so publishing
is atomic across the whole matrix. Assets upload with `gh release upload
--clobber` to a single prerelease tag, `game-latest` — deliberately a
prerelease, for the same reason `engine-latest` is: GitHub reserves the
"Latest release" badge for the newest non-prerelease tag, and this rolling,
always-replaced release must never claim it. There is no history of past
builds by design: `--clobber` replaces each platform's asset in place, so
`https://github.com/cleveralbatraoz/unseeing/releases/tag/game-latest`
always matches whatever is currently on `main`.

### What a player actually does

Download the zip for their platform from the `game-latest` release page,
extract it, run the executable — no Godot, no git, no build step. This is
the workflow issue #38 solved for designers, extended to the audience the
game actually ships to.
