# Unseeing — Engineering Wiki

Reference documentation and decision records for the project. The game
itself lives in the repo: one Godot 4.7 project (`game/`) plus one Rust
GDExtension wave core (`rust/`), exported to Windows, macOS, and web.

## Mechanics — how the game actually works

Written to be read **instead of** re-deriving the system from the source.
Start with the overview; it links onward and tells you which page answers
what. Every page names the file that is the source of truth for each claim.

- **[Mechanics Overview](Mechanics-Overview)** — the one idea, the two
  layers, the file map, the frame end to end, and the five laws that break
  everything if violated. *Read this first.*
- **[Mechanics — Rendering](Mechanics-Rendering)** — the two passes, the
  R/G/B channel protocol, the outline maths (silhouette Laplacian vs
  per-face superface-label crease), the always-on-top acoustic image, the
  mood layer.
- **[Mechanics — Waves](Mechanics-Waves)** — the 64-slot pulse pool, pulse
  kinds and their privileges, reflections and echo scheduling, and the
  analytic wall occlusion shared by Rust and GLSL.
- **[Mechanics — Sound Sources](Mechanics-Sound-Sources)** — the source
  abstraction (a Rust trait, not a base class, and why), the volume law,
  the fan and the radio, and how to add a third.
- **[Mechanics — Level and Objects](Mechanics-Level-and-Objects)** — the
  four solid shapes, what the level derives from an authored scene, **the
  role/label budget** (the superface merge law and the graph colouring that
  hands labels out), the shipped map, and the authoring recipe.
- **[Engineering — Setup](Engineering-Setup)** — from a fresh clone to a
  running world: the four tools and their exact versions, how the pinned Godot
  is found on any machine, the one bootstrap command, how to play the game, and
  what each refusal means. *Start here on a new machine.*
- **[Engineering — Build, Test, Deploy](Engineering-Build-Test-Deploy)** —
  the two toolchains and why, the gate, how to read a failure, vendoring,
  the binary policy, and the deploy traps that have each cost a real deploy.
- **[Engineering — Debugging and Observability](Engineering-Debugging-and-Observability)**
  — `WaveObserver` and the four verbs: how to ask the engine what it is
  doing instead of taking a picture of it, the refusal contract, and the one
  question the layer cannot answer. *(2026-08-11)*
- **[Engineering — Debug Tooling Install](Engineering-Debug-Tooling-Install)**
  — what to install on a workstation to drive that layer interactively
  (Node, the godot-mcp addon, the plugin toggle), why the addon must stay
  untracked, and what you lose by skipping all of it: nothing but
  convenience. *(2026-08-10)*
- **[Engineering — Development Method](Engineering-Development-Method)** —
  how work is conducted rather than how the game works: the superpowers
  skill plugin, the brainstorm → plan → execute → finish spine, the four
  conflicts it resolved against the old rules, and the traps. *(2026-08-10)*

## Research reports

- **[Research gdext Reliability](Research-gdext-Reliability)** — can godot-rust
  (gdext) be relied on long-term? Verdict: medium maintenance risk, accepted;
  the wasm toolchain is the concentrated risk. *(2026-08-02)*
- **[Research Linux CI and Shipping](Research-Linux-CI-and-Shipping)** — a Linux
  machine as the CI/CD server: fully viable, including Windows cross-builds;
  signed macOS exports stay on a Mac. Linux as a shipping target is nearly free.
  *(2026-08-03)*
- **[Research Steam Technical Readiness](Research-Steam-Technical-Readiness)** —
  what a Steam release technically requires and where the project stands.
  Verdict: the stack is sufficient; remaining gaps are desktop-UX polish.
  *(2026-08-03)*
- **[Research Editor Authoring](Research-Editor-Authoring)** — can a
  non-programmer author levels in the Godot editor without touching code?
  Verdict: yes, and the hard half is already built; the obstacles are binary
  delivery, edit-time invisibility and the census-pinned test gate — plus one
  silent bug that makes room prefabs impossible today (a wall snaps in LOCAL
  space but occludes in GLOBAL). *(2026-08-10)*
- **[Research Agent-First Debugging](Research-Agent-First-Debugging)** — how
  graphics apps, game engines, and agent-testing systems expose
  machine-readable debugging. Verdict: structured-snapshot-first is the
  measured industry consensus Unseeing already practices; the field's
  reproduction hierarchy (action log canonical, snapshots verified by
  re-simulation) shaped the reproduction-loop and pixel-oracle specs.
  *(2026-08-11)*

- **[Research Debug Layer Battle Test](Research-Debug-Layer-Battle-Test)** —
  the layer's first real fight: the issue #14 root cause and the superface
  rewrite. Verdict: it wins outright on relational questions (a rendering
  artifact root-caused with zero pixels, two proposed fixes killed without a
  GPU) and is blind on whether the truth it reports ever reached the screen —
  including a standing invariant that turned out to read the array the law
  itself wrote. Every pixel probe the campaign needed was built by hand and
  committed as a gate zero times. *(2026-08-13)*

## Method

The mechanics pages are written from the shipped code and are kept current
with it; where a constant is quoted, the file that owns it is named beside
it, and that file wins if the two ever disagree.

Each research report is the product of multi-source research: parallel
sweeps across official documentation, issue trackers, release registries,
and field reports, with every load-bearing claim independently fact-checked
against primary sources before it was allowed into the verdict. Claims that
failed verification are either dropped or explicitly marked. Findings are
time-stamped — toolchain facts in this ecosystem can change within weeks.
