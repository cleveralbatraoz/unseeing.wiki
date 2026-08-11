# Research — Agent-First Debugging in Graphics-Oriented Software

*2026-08-11. How modern graphics applications, game engines, and
agent-driven testing systems expose machine-readable debugging — surveyed
to design the missing stages of Unseeing's own layer. The designs this fed
are frozen in `docs/superpowers/specs/2026-08-11-reproduction-loop-design.md`
and `docs/superpowers/specs/2026-08-11-pixel-oracle-gate-design.md`; the
shipped layer is described on
[Engineering — Debugging and Observability](Engineering-Debugging-and-Observability).*

## 1. The verdict in one paragraph

Every mature system converged on the same doctrine Unseeing adopted
independently: **the primary observation is a compact structured snapshot;
the screenshot is a sibling tool, demoted, never deleted.** On top of that
doctrine the field agrees on a five-verb architecture — whole-state
snapshot, stable refs the agent passes back into act/explain tools, an
act→observe loop where every action returns the new state, analysis verbs
that return the rule-that-fired, and record → replay-to-point → dump →
machine diff. And on reproduction it agrees on a hierarchy: **the
input/action log is the canonical truth; a state snapshot is a cache that
must be re-derivable from it** — a restored state is trusted because
re-simulation matches, never because serialization looked complete.

## 2. Structured-first is measured, not aesthetic

- **Screenshot-only is the worst observation regime wherever it is
  ablated.** OSWorld and WebArena ablations: accessibility-tree/structured
  observation beats screenshots; the hybrid beats either; structure-only
  collapses exactly where the instrumentation is incomplete
  ([OSWorld](https://proceedings.neurips.cc/paper_files/paper/2024/file/5d413e48f84dc61244b6be550f1cd8f5-Paper-Datasets_and_Benchmarks_Track.pdf),
  [WebArena](https://arxiv.org/pdf/2307.13854)).
- **VideoGameBench** ([arXiv:2505.18134](https://arxiv.org/abs/2505.18134)):
  frontier VLMs given raw frames in real time complete **~0.48%** of games;
  pausing the emulator while the model thinks triples the score. Both fixes
  the field reached for — pause-while-thinking and structured state — are
  Unseeing's freeze-clock/step/snapshot loop.
- **lmgame-Bench** ([arXiv:2505.15146](https://arxiv.org/abs/2505.15146)):
  without a structured-perception harness, models score near random;
  with one, gains are large and consistent. The harness lmgame bolts on
  externally (screen → coordinate tables) is what `WaveObserver` produces
  natively and losslessly.
- **VLM-as-judge is unreliable for QA.**
  [VideoGameQA-Bench](https://asgaardlab.github.io/videogameqa-bench/):
  ~50% of VLM-generated bug reports are useful; visual-regression judgment
  is weak. Consequence adopted: the pass/fail oracle stays engine-side and
  structural; the agent drives exploration and reproduction.
- **Token economics.** Playwright MCP's accessibility snapshots run
  ~200–400 tokens vs thousands for a screenshot, and after one full
  snapshot only deltas are sent with `[unchanged]` markers
  ([playwright.dev/mcp/snapshots](https://playwright.dev/mcp/snapshots)).
  chrome-devtools-mcp budgets screenshots (JPEG/WebP, explicitly "to reduce
  context size") and leads with `take_snapshot`
  ([github.com/ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)).

## 3. Snapshot vs replay: the reproduction hierarchy

- **libTAS** ([tasvideos.org/EmulatorResources/LibTAS](https://tasvideos.org/EmulatorResources/LibTAS)):
  the input movie is canonical; a savestate is an accelerator whose
  validity is *verified* — loading refuses if the movie's input prefix does
  not match the state's recorded inputs.
- **BizHawk BK2** ([tasvideos.org/Bizhawk/BK2Format](https://tasvideos.org/Bizhawk/BK2Format)):
  the artifact pins everything sync-relevant (`SyncSettings` JSON, game
  hash, core version) beside a one-line-per-frame input log; a
  `StartsFromSavestate` flag marks state-anchored movies as a distinct,
  less-verifiable class.
- **GGPO** ([developer guide](https://github.com/pond3r/ggpo/blob/master/doc/DeveloperGuide.md)):
  save/load of full state every frame is a first-class engine requirement —
  and bit-exact determinism is *still* required, because a restored state
  is only correct if re-simulating from it reproduces the original. "RNG
  state is part of your game state"; renderers are not.
- **Omission is the silent killer of state serialization.**
  bevy_ggrs's documented top pitfall: anything unregistered survives
  rollback un-rewound and desyncs
  ([bevy_ggrs pitfalls](https://github.com/gschup/bevy_ggrs/blob/main/docs/pitfalls.md)).
  Emulators escape only because they own 100% of machine state behind one
  interface — a Godot game does not.
- **Riot's Chronobreak**
  ([riotgames.com — determinism implementation](https://www.riotgames.com/en/news/determinism-league-legends-implementation)):
  the closest precedent to exact-state reconstruction for incident replay;
  chose replay over serialization. Found: multiple uncontrolled PRNGs
  (unified into one), **six** clock APIs ("the single largest barrier"),
  pointer-keyed iteration order. Scoped honestly: *gameplay* deterministic;
  presentation and network outside the island.
- **Lockstep RTS discipline** (Factorio, AoE, SupCom, SC2): replay =
  initial state + per-tick inputs; **per-tick state checksums** catch
  divergence at the tick it happens instead of minutes later (AoE's deer
  that foraged differently surfaced as a food checksum long after;
  [1500 Archers](https://www.gamedeveloper.com/programming/1500-archers-on-a-28-8-network-programming-in-age-of-empires-and-beyond)).
  Replays pin the exact build and die on patches, by design.
- **OpenTTD** ([debugging_desyncs.md](https://github.com/OpenTTD/OpenTTD/blob/master/docs/debugging_desyncs.md)):
  the shipped hybrid — savegame anchors + command log + replay that
  re-validates derived caches per tick to localize divergence.
- **ALE `cloneState(include_rng)` / `restoreState`**
  ([ale.farama.org](https://ale.farama.org/release_notes/index.html)):
  restore-to-state as a first-class environment capability, enabling
  branching and tree search — possible only on a deterministic core, and
  `include_rng` exists because forgotten RNG was the last silent
  divergence.

**Unseeing's adoption (spec, 2026-08-11):** true restore as the mechanism
(the agent workflow is branching), replay demoted to *verifier* —
round-trip hashing plus advance-and-compare between an original and a
restored run, with a deliberate-break acceptance test.

## 4. Determinism discipline, and Godot specifics

- **Scope is same-build, same-platform.** Cross-platform float determinism
  is effectively unattainable
  ([Gaffer on Games](https://gafferongames.com/post/floating_point_determinism/));
  Jolt guarantees determinism same-binary only, and the Godot integration
  explicitly disclaims even that
  ([godot-jolt#548](https://github.com/godot-jolt/godot-jolt/discussions/548)).
- **Godot Physics carries no determinism guarantee of any kind** —
  documented nondeterministic even within one instance on one machine
  ([godot#112976](https://github.com/godotengine/godot/issues/112976)).
  Anything sim-relevant that flows through the physics servers is outside
  the deterministic island: it must live in Rust or be recorded as input.
  Unseeing's two-layer split already draws this boundary; the character
  controllers (hero capsule, cat) are the residual exposure, and the
  reproduction spec *measures* it rather than assuming it away.
- **`Input.parse_input_event` does not propagate under `--headless`**
  ([godot#73557](https://github.com/godotengine/godot/issues/73557), open).
  The proven transport — verified in this repo's vendored gdUnit4
  (`game/addons/gdUnit4/src/core/GdUnitSceneRunnerImpl.gd:554-589`) — is
  `Input.action_press`/`action_release` for polled state plus direct
  handler delivery. Consequence: **record action tapes at named-action
  level, never OS-event level.**
- **`--fixed-fps` + Movie Maker mode** are Godot's built-in fixed-timestep
  harness: delta is always 1/N, the run goes as fast as the hardware
  allows, output is identical
  ([creating movies](https://docs.godotengine.org/en/stable/tutorials/animation/creating_movies.html)).
- **`RandomNumberGenerator` streams changed across Godot versions**
  ([godot#27856](https://github.com/godotengine/godot/issues/27856)) — a
  seed alone does not survive an engine upgrade; artifacts must pin the
  build.
- Godot's own save-game guidance: explicit versioned dictionaries, never
  pickling the live tree, `full_objects=true` is an arbitrary-code-execution
  vector on untrusted files
  ([saving games](https://docs.godotengine.org/en/stable/tutorials/io/saving_games.html)).

## 5. Loop contracts worth copying

- **Gymnasium** ([env API](https://gymnasium.farama.org/api/env/)):
  `reset(seed, options) → (obs, info)`, `step(action) → (obs, reward,
  terminated, truncated, info)`. Seed only at reset; *terminated* (world
  outcome) kept distinct from *truncated* (budget exhausted) — the split a
  step-until tool needs so a timeout is never misread as a game outcome.
- **satelliteoflove/godot-mcp**
  ([github](https://github.com/satelliteoflove/godot-mcp)): the most
  loop-mature Godot MCP — `godot_game_time` (freeze / step exact slices /
  step-until-condition) with inputs scheduled *inside* the stepped window:
  "observation never races the game." Epic's official Unreal MCP (UE 5.8)
  enforces the same invariant by serializing every tool call onto the game
  thread. The two capabilities Unseeing's documented loop still lacks are
  exactly these: a time-control verb and transactional input riding.
- **Act by ref, never by coordinate**
  ([Playwright MCP](https://github.com/microsoft/playwright-mcp)): snapshots
  mint short-lived handles on actionable entities; tools accept handles;
  stale handles are rejected after state changes, never silently reused.
- **Layered, keyed observations**
  ([NetHack LE](https://arxiv.org/abs/2006.13760)): one observation dict
  serving the same world at several semantic levels (ids / stats / message
  / raw screen), consumers subscribe to the keys they need; stable integer
  entity ids (Unseeing's oid palette is exactly this) and fixed-shape
  collections that diff cleanly.
- **The language view is a deterministic lens, not a perception step**
  ([nle-language-wrapper](https://github.com/ngoodger/nle-language-wrapper)):
  egocentric relational text ("tame little dog adjacent southwest")
  rendered by code from the exact state — for a blind-hero game, also
  thematically exact.
- **Structured world state as the whole observation**
  ([Voyager](https://arxiv.org/abs/2305.16291) on Mineflayer): no pixels
  anywhere; code as the action space; environment events, execution
  errors, and self-verification as separate feedback channels.
- **Two verbs the engine protocols ship that Unseeing lacks:** `+watch`
  push streams (subscribe to evictions/reveals instead of polling) and
  self-description (`registry.schema` / `rpc.discover`) — arrived at
  independently by
  [Bevy BRP](https://docs.rs/bevy/latest/bevy/remote/index.html) and
  [Unreal Remote Control](https://dev.epicgames.com/documentation/unreal-engine/remote-control-for-unreal-engine).
  Deferred, recorded in the reproduction spec's out-of-scope.
- **The in-repo convention is crystallizing**: ship the debug surface and
  the agent-facing documentation together, and state *negative* contracts
  (what a tool cannot see) as formally as capabilities —
  [microsoft/DebugMCP](https://github.com/microsoft/DebugMCP) serves its
  AGENTS.md as MCP resources read at runtime. Unseeing's
  explain-ray-is-not-a-shader-oracle warning is this genre; every new verb
  owes its equivalent. Community MCP skins churn (bevy_brp_mcp is already
  archived) — keep the durable logic in-engine, the MCP layer thin.
- **Record → replay-to-point → dump → machine diff**
  ([apitrace](https://github.com/apitrace/apitrace/blob/master/docs/USAGE.markdown)):
  `diff-state` over two JSON dumps at chosen points of a deterministic
  replay is the debugging primitive; a regression report reads "slot 12
  gain 0.31 → 0.24", not two blobs. This is the `diff` verb the
  reproduction spec adds. For the one question Rust-side state cannot
  answer — does the GPU agree — RenderDoc's headless Python API and
  structured captures show even that has a no-pixel-staring form.

## 6. Where Unseeing stands against the field

Already state-of-the-art: the structured-snapshot-first doctrine (adopted
here before the convention had a name), the refusal/`unknown` honesty
grammar, analysis verbs that return the rule-that-fired, and in-repo
agent documentation. Behind the field, as of this survey: no
restore-to-state, no action tape, no diff verb, no time-control/step-until
tool, no `+watch`, no self-description — the first three are the
reproduction-loop spec; the rest are recorded deferrals. The pixel oracle
gate covers the one honesty hole the field also names: a structured layer
must not silently side with its own model against the screen.
