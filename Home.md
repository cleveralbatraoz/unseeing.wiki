# Unseeing — Engineering Wiki

Research and decision records for the platform/infrastructure side of the project.
The game itself lives in the repo: one Godot 4.7 project (`game/`) plus one Rust
GDExtension wave core (`rust/`), exported to Windows, macOS, and web.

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

## Method

Each report is the product of multi-source research: parallel sweeps across
official documentation, issue trackers, release registries, and field reports,
with every load-bearing claim independently fact-checked against primary
sources (registry APIs, release asset lists, vendor documentation) before it
was allowed into the verdict. Claims that failed verification are either
dropped or explicitly marked. Findings are time-stamped — toolchain facts in
this ecosystem can change within weeks.
