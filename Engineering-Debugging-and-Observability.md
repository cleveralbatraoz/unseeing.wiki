# Engineering — Debugging and Observability

Debugging this game used to mean taking a picture of it. A picture is the
worst observable there is: slow to produce, expensive to read, and mute
about causes. It can show that a seam did not draw. It cannot say that two
solids were handed the same object id.

This page describes the layer that replaced the picture for three of the
four question classes — *is this visible*, *what happened over time*, and
*where is everything*. The fourth, *does it look right*, still needs
pixels and is **not built**; see [§13](#13-what-is-not-built).

A fifth question landed with the reproduction loop, and it is answered
here too: *can I stand in that instant again*. The layer now reads a whole
world out as one value and writes that value back into a running game —
[§10](#10-the-blob) and [§11](#11-the-restore-transaction).

Sources of truth: `rust/src/nodes/observer.rs` (the reader) and
`rust/src/nodes/restorer.rs` (the writer);
`rust/src/observe/{mod,pool,evict,ray,oids,reflect}.rs` and
`rust/src/reproduce/{mod,blob}.rs` (all the law);
`rust/src/nodes/game.rs` (`UnseeingGame`, the composition root — injection,
and the env half of a restore; the retired `main.gd` fell silent on the
switchover);
`game/tests/{observer_test,restore_test,restore_transaction_test}.gd` and
`game/tests/data_skins_test.gd` (the pins);
`game/tests/probe/restore_probe.gd` with `tools/restore_probe.sh` (the
reproduction gate); `tools/probe_visibility.sh` with the five probe scenes
under `game/tests/probe/` (the rendered gate, [§8](#8-the-three-transports)).

*Current as of the wall-law and reconstruction-guard merge (2026-08-19,
commit `424e67a` on `main`): 568 cargo cases, 354 gdUnit4 cases across 32
suites. Constants quoted here are the shipped values; the file named beside
each one wins if they ever disagree.*

---

## 1. The one rule, and the one thing this tool cannot do

**A vacuous pass is worse than a failure.** An observation that returns
plausible numbers when it cannot see is more dangerous than no observation
at all, because the reader will believe it and debug the wrong thing. Every
design decision below — the one-key refusal, the omitted key, the NaN
sentinel, the request/collect split — falls out of that single rule.

And the limit that rule forces us to state first, before any of the
capabilities:

> ### ⚠ `explain_ray` does NOT prove the shader is right.
>
> It is an oracle for **what Rust believes**, never for **what the screen
> draws**. `explain_ray` re-runs `rust/src/sight.rs` (plus the muffle law
> `source_muffle` it calls in `rust/src/level_plan.rs`) and touches
> no GLSL at all.
>
> **No gate in the PIPELINE asserts that the shaders are CORRECT.**
> `cargo test` and gdUnit4 never execute GLSL. The browser smoke gate
> (`test/web_smoke.sh`, run from `ci/pipeline.sh`) *does* — it loads the real
> wasm export in headless Chrome under SwiftShader
> (`--enable-unsafe-swiftshader`), so every shader in the game genuinely
> compiles and runs there. It asserts that the loader overlay
> went away, that **at least 40 pixels** are brighter than 24
> (`test/web_probe.py` fails on `lit < 40`, so exactly 40 passes), and — the
> G-channel stage — that a `?gprobe` reload, which hides the hearing quad so
> the data pass reaches the screen raw, shows **more than one** distinct
> G level, which catches a `CUSTOM0` binding that died wholesale. That is a
> shader which fails to compile, a canvas that stays black, and a dead label
> lane. It catches nothing finer. A shader-only edit that
> leaves `sight.rs` untouched can make the picture badly wrong while every
> pipeline gate stays green.
>
> The sibling pin `test_pool_slab_test_mirrors_the_rust_reference`
> (`game/tests/data_skins_test.gd`) compares the shader **as text**, via
> `String.contains` assertions. The wall-law campaign widened it — it now
> names the graze window, the axis-parallel branch (`abs(d[k]) < 1e-6`),
> the per-wall `wall_contains(u_walls[i], from, u_wall_y[i])` birth-wall
> skip, the NaN-blocking `!(wall_entry(from, to, rect, yspan) > 1.0)`
> negation, the `wall_empty` refusal and the `wall_near` early out — but a
> substring pin is structurally blind to *inserted* code, and it still
> names none of these constructs in `game/shaders/pulse_pool.gdshaderinc`:
>
> - the `for (int k = 0; k < 3; k++)` slab-loop bound
> - the `t0 > t1` early return inside it
> - the `lo`/`hi` slab packing (`vec3(rect.x, yspan.x, rect.y)` and its twin)
> - the **Z half** of `wall_near` (only the X half is pinned)
> - the `i >= u_wall_count` loop breaks
>
> Concretely: narrow that slab loop to `k < 2` and every wall in the game
> becomes infinite along Z. `cargo test` stays green, gdUnit4 stays green,
> the smoke gate still finds a lit canvas and its G levels, `explain_ray`
> keeps answering correctly — and the screen is ruined. **If Rust and the
> screen disagree, this layer will side with Rust and tell you the shader is
> fine.**
>
> What stands against that today is the **rendered probe suite**
> (`tools/probe_visibility.sh`, [§8](#8-the-three-transports)): five scenes
> on a real GPU that measure the data channel and gate the occlusion law on
> actual pixels, at points `explain_ray` vouches for. It is deliberately
> **on demand, outside `ci/pipeline.sh`** — headless CI renders nothing —
> so a break of this class is caught only when someone runs it. The
> *general* closure still does not exist in either of its two shapes: a
> per-ray comparison of `explain_ray`'s prediction against pixels (the
> 2026-08-11 pixel-oracle spec, [§13](#13-what-is-not-built)), or a
> **checksum pin** on the include's normalized source, so *any* edit —
> inserted, deleted or reordered — forces a deliberate re-pin instead of a
> silent pass. Extend the suite's probes; do not rebuild them.

Everything else on this page is trustworthy in the way the tests below pin
it. This one is not, and no passing gate will tell you so.

## 2. The two nodes

`WaveObserver` (`rust/src/nodes/observer.rs`) is a plain `Node`, registered
like every other Rust class. It owns nothing, drives nothing, and adds no
law: it holds handles to the systems it was **injected** with, calls the
pure functions in `rust/src/observe/` and `rust/src/reproduce/`, and
converts the results to `VarDictionary` so `JSON.stringify` can encode
them.

`WaveRestorer` (`rust/src/nodes/restorer.rs`) is its exact opposite and the
only write-side node in the layer: it drives every system and reads none.
It adds no law either — it parses a blob with the observer's own parser,
walks the subsystem restore doors in one fixed order, and then asks the
**observer** to read the world it just wrote ([§11](#11-the-restore-transaction)).

The composition root builds both exactly as it builds `HeroBody` and
`WaveLevel`. That root is now itself a Rust node — `UnseeingGame`
(`rust/src/nodes/game.rs`), which `main.tscn` boots directly since the
switchover retired `main.gd` — and its `ready()` allocates the observer,
calls `inject(level, camera)`, `inject_hero(player)` and
`inject_body(hero)`, then allocates the restorer and hands it
`inject(level, player, hero, observer)`, in that order, before either
enters the tree.

Every handle is optional and re-checked on every call, on both nodes. The
wave pool is deliberately *not* injected separately — the level already has
it, and two references to one pool could disagree. Both nodes reach it
through `WaveLevel::pulse_handle()` and the shared `pulse_core()` helper,
accepting either a `WaveCore` directly (as a suite hands one over) or the
GDScript `Pulses` shim, via its public `core()` accessor — a test-facing
fixture now, at `game/tests/pulses.gd`, since the shipped path talks to
`WaveCore` directly. **The restorer writes through the same handle
the observer reads through**, on purpose: two ways of finding one pool is
exactly how a restore ends up writing into a core nobody is rendering from.

The three injections on the reader are three nodes, not one convenience
split: the hero (`inject_hero`) and the hero's **body** (`inject_body`,
which owns the viewmodel and its footstep clock) are separate objects, and
a suite that only snapshots may leave the body unset exactly as before —
only [Capture](#35-capture) reads it.

**Injection is the whole API surface for setup.** There is no autoload, no
singleton, and no global state.

### It runs while the world is paused

`_ready` sets `ProcessMode::ALWAYS`. This is required, not a nicety: the
documented live loop's *first* move is to freeze the world, and an observer
that stopped ticking under a pause would answer `pending` forever to every
reflection question asked inside the loop it exists to serve. `SettingsMenu`
opts out of its own pause for the same reason.

**This rests on Godot servicing space queries while the tree is paused.**
Verified on the pinned 4.7.1 headless build; `test_a_frozen_world_still_answers`
(`game/tests/observer_test.gd`) is the *only* guard if a future engine
version changes it. If that test ever starts failing, this is why.

The **restorer** sets no process mode at all, and that is the same rule
rather than an exception to it: it has no per-frame life to gate — no
`_process`, no `_physics_process`, nothing the pause could stop. A frozen
tree stops the engine's callbacks and never a direct call, and being called
on a frozen world is the only way that node is ever meant to work.

## 3. The six verbs

| verb | entry point | status |
|---|---|---|
| **Snapshot** | `snapshot(now) -> Dictionary` | shipped |
| **Diff** | *none* — the caller samples two snapshots and compares them | **no code, by design** |
| **Explain** | `explain_ray`, `explain_oids`, `explain_eviction`, `request_explain_reflection` + `take_explanation` | shipped |
| **Digest** | `observe::digest::reduce(...)` | **NOT BUILT** — the pixel layer |
| **Capture** | `capture(now, env) -> Dictionary` | shipped — [§3.5](#35-capture) |
| **Restore** | `WaveRestorer.restore(blob, env_after) -> Dictionary` | shipped — the one WRITE verb, [§3.6](#36-restore) |

Plus one accessor, `ray_fan_size() -> int`, served from the same
`ray_fan::RAYS` the engine casts from (26), so a reader comparing it against
an explanation's `rays_cast` is reading one number rather than two that can
drift.

### 3.1 Snapshot

`snapshot(now: float) -> Dictionary` — the whole state vector for one frame.
Composed by the pure `observe::frame(...)`; the boundary only knows how to
fetch the arguments.

| key | contents |
|---|---|
| `now` | the clock you passed in |
| `flick` | the `u_flick` value the world skin is **actually holding**, read back off the material — not recomputed. Omitted when the material cannot answer (see [§5](#5-the-unknown-grammar)) |
| `slot_scan_limit` | the shaders' per-pixel loop bound — **a high-water mark, never a census** (below) |
| `live_slots` | how many slots actually report `"Live"` |
| `slots` | 64 entries, always — one per pool slot |
| `next_eviction` | `{slot, rule, victim_kind}`: which slot the next emit would claim |
| `echoes` | every reflection scheduled and not yet fired, in the drain's own order (below) |
| `sources` | one entry per sound source (below) |
| `wall_rects` | `PackedVector4Array` of the occluder table |
| `wall_truncated` | `true` once the table has reached `MAXW = 32` (`rust/src/sight.rs`), because walls may then have been dropped |
| `camera` | `{position, forward, fov}` — `forward` is the negated third basis column, since a Godot camera looks down its own −Z; `fov` is the vertical angle in degrees, without which a reader cannot work out what should be on screen |
| `spawn` | `{position, yaw}` — where the hero woke, lifted to capsule height. The one landmark every other world coordinate is read against, and the only place it is published |
| `hero` | `{position, velocity, yaw, pitch, last_tap, tap_target, tap_queued, queued_waves}` — the hero bound at the same instant as the pool: body transform and velocity, the eye's pitch, the cane's clocks, the queued-intent flag, and the wave out-tray (each entry keyed `type`/`at`/`max_r`/`speed`/`gain`/`echoes`/`normal`, the same vocabulary as the player's own `queued_waves()`). Injected separately via `inject_hero(player)` (`rust/src/nodes/game.rs`); **absence is named, not refused** — no player, a freed player, or a camera-less player all omit the key and push `"hero"` into `unknown`, deliberately unlike the camera (see [§4](#4-the-refusal-contract)): the hero is additive equipment, the eye is not |
| `unknown` | the names of every field that could not be observed |

> ### `slot_scan_limit` is a BOUND, not a count
>
> It is `PulsePool::live_count` — *highest live slot + 1* — and it **spans
> holes**: a dead slot 0 under a live slot 1 scans to 2. The shaders need
> exactly this to break their per-pixel loop. The shipped pool wraps
> continuously, so once slot 63 has been claimed it sits at **64 for that
> slot's whole lifetime** while perhaps twenty slots are live. A reader who
> took it for a census would diagnose a saturated pool and chase eviction
> pressure that is not there. **`live_slots` is the count**, derived from the
> same `slots` array beside it, so the two always agree with the per-slot
> `state` a reader sees.

Each **slot** carries `index`, `state`, `kind`, `origin`, `birth`, `max_r`,
`speed`, `gain`, `beam`, `cos_half`, `ring_radius`, `age`, `remaining`,
`end`. `state` is the spelled-out wire string `"Never"` / `"Expired"` /
`"Live"` — spelled out rather than derived from `Debug`, because a reader's
parser is a contract and an enum rename must not silently break it. The same
holds for the eviction `rule`: `"Expired"`, `"OldestRecurring"`,
`"OldestOverall"`, `"Fallback"` (`rust/src/observe/evict.rs`).

`"Never"` is the `dat.x = -1` virgin sentinel from
[Waves §1](Mechanics-Waves). It is checked **first**, because reconstructing
`end` from a virgin slot's lanes computes `0.0/0.0` and yields NaN, and NaN
compares false against everything — the slot would report neither live nor
expired.

Each **echo** carries `at_t`, `pos`, `gain` and `fires_in`. An echo is an
APPOINTMENT — booked the instant the reflection fan finds a surface, fired
when the primary wavefront reaches it — so "the echo fired a frame late" and
"the echo was never scheduled" are different bugs that look identical in a
single frame of pixels. `fires_in` goes **negative** once the moment has
passed while the drain has not run, deliberately: clamping at zero would hide
how late a late echo is.

Each **source** carries `name`, `position`, `volume`, `reach`, `cadence`,
`next_emit`, `walls_to_eye`, `source_volume`, `source_muffle`,
`slot_pressure`. `cadence` is the
interval the gate books by, read live off the designer's knob; `next_emit` is
the appointment it is holding, on the same simulated clock. A gate that
**cannot** fire — a non-positive or non-finite interval, or a source that
never built — reports no `next_emit` at all rather than the stale date it is
sitting on (see [§5](#5-the-unknown-grammar)). Between them they answer "the
fan has gone quiet", which otherwise could only be answered by waiting to see
whether it stayed quiet.

The split between `walls_to_eye` and the `source_volume`/`source_muffle`
pair is deliberate and worth understanding:

- `walls_to_eye` is a **question**, asked here against the same `sight`
  oracle the shaders transliterate.
- `source_volume` and `source_muffle` are **state**, the two instance
  uniforms of the same names (`u_source_volume`, `u_source_muffle`) read
  straight back off the source's limbs (`standing_image`,
  `get_instance_shader_parameter`), because `WaveLevel::tick_sources`
  composed them and pushed them. They are reported **apart** because the
  renderer consumes them apart — the shader forms
  `muffle * max(wave, volume)` per fragment
  (`render::reveal::source_image`, callable as
  `WaveCore.compose_source_image`), so a product the observer formed at
  the boundary would be a number no shader is holding. The old single
  `source_floor` product died with that law; recomputing either half here
  would put the same rule in two places, and the two would agree right up
  until the frame they mattered.

The **eviction rule** and the pool contract itself are on
[Waves](Mechanics-Waves); this page does not restate them.

### 3.2 Diff

There is no diff function and there will not be one. The caller samples two
snapshots and compares them. A stored history would only be state to
invalidate, and every transport already round-trips.

### 3.3 Explain

Pure re-computations over modules that are already deterministic. None of
them mutates anything — see [§7](#7-observation-never-mutates).

**`explain_ray(from: Vector3, to: Vector3) -> Dictionary`** — what the walls
do to one sight line. Returns `from`, `to`, `camera_crossings`,
`source_crossings`, `prop_crossings`, `visible_air`, `first_wall`,
`wave_transmission`, `source_transmission`, and a `walls` array of per-wall
verdicts (`index`, `name`, `rect`, `span`, `crossed`, `contains_origin`).
There is no single `wall_top` any more: each verdict carries its own world-Y
sweep in `span` — the `u_wall_y` lane — because an occluder now carries the
span of the box it stands for, so a lifted wall and a floor-standing one no
longer share one answer. A wall answers by
the name it has in `game/scenes/level_01.tscn`.

The names are read off the wall handles the level kept **when it derived the
table**, not off a fresh walk of the scene. `names[i]` claims to name
`wall_rects[i]`, and the table is derived once, at `_ready` — so a walk that
found the tree rearranged since would slide every name one slot off its rect
and blame an innocent wall. (It also cost an O(scene nodes) walk with a
dynamic-cast probe per node, per sight line.) The handles are live: a renamed
wall reports its new name, and a wall freed since derivation keeps its slot
under a `<freed wall N>` placeholder rather than shifting everyone after it.

The two wall-crossing counts differ **only** on the birth wall — the camera
occluder counts every wall, the source occluder skips the one that contains
the origin. That asymmetry is the reason a tap struck flush on a wall still
lights that wall's near face; it is documented on
[Waves §4](Mechanics-Waves). `wave_transmission` is `sight::reveal_visibility`
applied to `sight::blocked_from` — the SAME predicate the shipped shader
asks (`wall_blocked_from`), composed the same way round, rather than an
equivalent restatement of
it — so `1.0` with a clear line, `0.0` behind any wall, for every kind
alike, never a fraction. `source_crossings` is reported beside it because a
reader debugging a sight line still wants to know how many walls stand
there, even though the law stops caring after the first. Meanwhile
`source_transmission` is the engine's own `level_plan::source_muffle`
**called**, not restated: `SOURCE_THROUGH` per wall over `camera_crossings`
and `prop_through` per prop over `prop_crossings` — the solids
`spans_the_corridor` refused, which stop no wave but each dim a standing
image, and which are the only thing that explains a source reading muffled
with zero walls crossed. The transmissions answer
different questions off different occluders and neither composes with the
other. (Before 2026-08-14 this field was named `hum_transmission` and read
`HUM_THROUGH^n`; the rename tracks the law's change, not just its name —
see [Waves §4](Mechanics-Waves).)

`visible_air` and `first_wall` are the ring-cut law made answerable: HOW FAR
the eye sees air along this ray, in metres — the whole way to the lit point,
or only as far as the nearest wall it enters (`sight::visible_air`) — and
which wall ended it, as an index into `walls` (`-1` when nothing did). The
cut is a **distance, never a flag**, because the hearing pass clips a
shell's ring at the wall it enters rather than merely deciding blocked or
clear; this is the law that already shipped as a visible defect — rings
drawn through a wall over an x-rayed source — and a maintainer asking "why
did my ring vanish at this pixel" had no structured answer for exactly the
law most likely to have eaten it.

**Read [§1](#1-the-one-rule-and-the-one-thing-this-tool-cannot-do) before
using this for a shader bug.**

**`explain_oids() -> Dictionary`** — two censuses at two different
granularities, both over the same painted level, because the superface
campaign (2026-08-12) gave the label law a real per-FACE postcondition
without deleting the older per-SOLID one that still answers a question the
new one cannot.

**`superfaces`** and **`faults`** are the new surface, reading
`WaveLevel::face_census()` — the exact `faces`/superface-classes/labels the
last `paint_labels()` derive produced, no second computation:

- `superfaces`: one entry per class the colouring produced,
  `{"class": i64, "members": [name, ...]}` — the distinct solids
  contributing a face to that class, first-appearance order. A genuine wall
  junction (BorderNorth and DividerNorth on the shipped map) lands in ONE
  class together, because their touching faces are coplanar and same-facing
  and therefore share one label bit-for-bit by construction.
- `faults`: the postcondition itself — `{"name_a", "name_b", "label_a",
  "label_b"}` per pair `render::superface::is_merge_candidate` calls a
  merge candidate (same-facing, coplanar, genuinely overlapping) whose
  labels are NOT `.to_bits()`-identical.
  **Know what it can and cannot report.** Reading the level's own face
  census — the only way anything calls it — the merge law and this census
  share one predicate and one labels array, so a merge candidate reads the
  same array element twice and `faults` is empty for any level, any
  geometry, any bug. It is the design's *impossible by construction* goal
  reported back, useful as a statement of intent and as a refusal channel
  (a census that cannot run answers `unavailable`, never an empty list),
  but it touches no mesh bytes and cannot go red on a bad bake. The bake is
  pinned by the shipped-map cases that read real `ARRAY_CUSTOM0` and locate
  faces geometrically:
  `test_a_junction_style_pair_merges_its_cap_and_separates_its_corner`,
  `test_shipped_walls_clear_the_floor_and_ceiling_labels` and
  `test_shipped_touching_boxes_draw_their_seam` (all `map_test.gd`).
  This is the direct descendant of the pre-superface
  `coplanar_fights`/`EyeBand` census that used to live in
  `rust/src/observe/oids.rs` — that machinery (the eye-height gate, the
  walk-bob-widened gaze, the `CREASE_FLOOR` fade) is GONE outright, because
  the real per-face law makes "is this pixel near the eye's sightline"
  irrelevant: a fault is a fault on any plane, always, not only the ones a
  standing hero happens to be looking at.

**`pairs`, `violations`, `oids`, `names` and `min_sep`** are the OLD surface
and are byte-for-byte unchanged (`WaveLevel::oid_census`, formerly named
`assign_oids`, still the source; `min_sep` is `render::labels::MIN_SEP`
= 0.08 — the crate's ONE definition now that `oid_palette`'s duplicate
copy is gone). They still answer their question correctly for what they were
always scoped to — two SEPARATE solids that never coplanar-merged — but
read every touching pair the census reports, merged or not, with no
merge-aware filtering. Each entry's `oid`/`draws` is `mesh_first_label`'s
bridged read: one mesh's FIRST `CUSTOM0` vertex standing in for the whole
solid. That bridge is EXACT for a solid that never merged (the singleton
collapse guarantees one uniform label across every one of its faces) and
only APPROXIMATE for one that did — a merged solid's bridged value names
only its own first face's class, never the partner's it fused with. A
genuinely merged pair (BorderNorth/DividerNorth) is therefore checked here
exactly like any other touching pair, and today it happens to read clean
only because neither wall's ordinal-0 face is the one that actually
merged — an **open fragility**, not a property this code enforces. It is
measured, not theorised: point `mesh_first_label` at ordinal 3 instead of 0
and this census reports eighteen false violations across the shipped wall
network. The shipped-map SEAM PIN no longer rides on it (it moved to
per-face labels in `map_test.gd::test_shipped_touching_boxes_draw_their_seam`),
but `observer_test.gd::test_the_shipped_level_has_no_object_id_violations`
still exercises this census and inherits the fragility, which its own doc
comment now states. Do not trust `pairs`/`violations` to answer a
merge-side question.

**`HeroBody` is not in either census and cannot be**: it is a child of the
composition root, not of the level, so the level's own walk never sees it.

`superfaces` is the observable that actually answers "why did that seam
disappear" without a single pixel: it says, per class, which solids the
merge law fused — so a seam that vanished is either a class two solids
share (a melt, intended or not) or a colouring that put two classes too
close. `faults == []` states the invariant that makes the first case safe;
`pairs`/`violations` remain useful for "are these two NAMED solids
separated enough", which is a different, coarser question.

**`explain_eviction(now: float) -> Dictionary`** — which slot the next sound
would claim and by which of the four rules. Eviction happens between frames
and overwrites its own evidence, so this is **re-derived**, never observed —
and never by calling `emit`, which would answer the question by changing it.

**`request_explain_reflection(...)` / `take_explanation(id)`** — the golden
angle fan, accounted for. See [§6](#6-the-physics-context-split).

### 3.4 Digest — not built

`observe::digest::reduce(pixels, width, height, oid_table, grid)` does not
exist. If you are looking for lit fraction, per-oid pixel counts,
silhouette-versus-crease run counts, or melted-pair detection *from actual
pixels*, it is Plan 2 and nobody has built it — and the 2026-08-11
pixel-oracle spec deliberately defers the digest in favour of the oracle
comparison alone (see [§13](#13-what-is-not-built)).

What does exist, and is not part of this layer, is the **rendered probe
suite** ([§8](#8-the-three-transports)): five windowed scenes driven by
`tools/probe_visibility.sh`, of which `game/tests/probe/occlusion_probe.gd`
reads the framebuffer back and gates eleven checks at hand-chosen projected
points. Hand-chosen is the operative word: a point list, not a structured
reduction — but it is the machinery Plan 2 should
grow from. See [§13](#13-what-is-not-built).

### 3.5 Capture

`capture(now: float, env: Dictionary) -> Dictionary` — the whole world at
`now` as one **restorable value**, the blob. Same node, same refusal
grammar, and two differences from a snapshot that decide everything else
about it.

**Strictly WIDER.** A snapshot is a report on the systems an agent asks
questions about; a blob is a world. Everything below reaches a blob and
none of it reaches a snapshot:

| group | what only a blob carries |
|---|---|
| `slots` | all 64 slots verbatim — the f32 shader lanes **and** the f64 shadow (`t0`, `end`, `kind`) that eviction and the live count actually run on (`WaveCore::capture_pool` → `PulsePool::capture_slots`). Dead slots and virgin sentinels included: a restore that left a stale pulse behind must not hash like one that did not |
| `echoes` | the whole appointment book, in the drain's own discovery order (`EchoQueue::capture`). **Never sorted** — slot assignment depends on that order |
| `sources` | `name` and `next_emit`, and nothing else: everything else about a source is designer-authored and already in the scene, so the blob **names** sources rather than describing them |
| `hero` | the snapshot's hero group plus `viewmodel` — ten fields (`ViewmodelCapture`, `rust/src/viewmodel.rs`) including the footstep clock `step_t` and the shoe alternation `step_side`. That group lives on `HeroBody`, which is why the observer needs a third injection to capture at all |
| `cats` | each cat's whole private life (`WaveCat::capture_state`): the brain's two PCG words, roam rect and state-machine variant with its payload; the gait's phase, amplitude, four planted paws, four aims and four swing flags; the five-node tail; the last-built pose; the presence cadence's appointment, `sit`, `sim_t` and `last_pos` |
| `env` | the nine fields the composition root owns on its own node and no injected handle can see — [§10.3](#103-the-env-contract) |
| header | `format_version`, `level_scene`, and the state `hash` ([§10.1](#101-the-format-and-the-hash)) |

**Strictly STRICTER.** There is **no `unknown` array in a blob.** A report
may admit a gap; a world with a group missing restores into a different
world while hashing like a valid one. So the first subsystem that cannot
answer refuses the **whole** capture, one key, exactly as an uninjected
snapshot does — the same all-or-nothing rule the camera already enforced
for snapshots, applied to every group at once.

The capture-only refusals (`rust/src/nodes/observer.rs`), each of them a
state a snapshot would have reported as an omission instead:

| reason | when |
|---|---|
| `observer was never injected the hero — a blob carries the hero whole` | no hero. A snapshot names this in `unknown` and reports the world around it |
| `the injected hero has been freed` | as above, after a teardown |
| `the hero never built its eye — the game is not running` | no pitch to carry, and an invented level gaze is a guess |
| `observer was never injected the hero body — the viewmodel clocks live there` | the third injection was skipped |
| `the hero body never built its viewmodel — the game is not running` | an uninjected `HeroBody` refused to build. A default pose would restore a walker mid-stride as one standing still |
| `a level cat was never built — capture refuses a defaulted cat (<name>)` | a defaulted cat is a cat with a different life |
| `a source holds no beat appointment — the level has not ticked (<name>)` | see below |
| `the env group is missing or malformed: <key>` | the one group no type signature guards, so the refusal names the **key**, not the group — and wears this grammar rather than the codec's dotted-path one, because the reader who has to fix it is looking at `UnseeingGame::capture_env` (`rust/src/nodes/game.rs`) ([§10.2](#102-the-json-boundary-and-its-three-hazards)) |

A **source with no appointment** is the sharpest of those, and it is not a
harmless zero: restoring it would leave the cadence gate to book a fresh
date off the restored clock, and the level would sound one wave the
original never made. That is the spurious beat the whole appointment
capture exists to stop ([§11](#11-the-restore-transaction)).

**`now` and `env.now` are the same instant said twice, and neither is
trusted over the other** — they are compared bit for bit, and a blob dated
at two instants is refused. Every appointment in it is dated against that
clock.

**The camera is NOT fetched, and that is not an oversight.** A snapshot
refuses without one because `walls_to_eye` and the camera group are
measured from the eye; a blob carries neither, and refusing for a subsystem
the artifact does not contain would be a refusal that misnames its own
limits.

Capture is a read like every other verb here: `&self`, every handle bound
immutably, nothing emitted, drained, advanced or drawn from
([§7](#7-observation-never-mutates)).

### 3.6 Restore

`WaveRestorer.restore(blob: Dictionary, env_after: Dictionary) ->
Dictionary` — apply a blob to the running world as one refuse-or-succeed
transaction, then prove it.

```gdscript
{"restored": true, "hash": "3f0a1c7e9b2d4456"}   # the RESTORED world's own hash
{"unavailable": "…"}                              # the same one-key refusal, §4
```

The hash handed back is computed from a **second capture** of the world
that was just written, never copied from the blob: a verdict that echoed
the blob's own hash would agree with itself no matter what the world holds.

`env_after` is the composition root's env group taken **after** it applied
the blob's env half. Callers do not build that themselves — they call
`UnseeingGame.restore_blob(blob)`, which owns the whole choreography
([§11](#11-the-restore-transaction)). The order, the refusal semantics and
the proof are that section; this is only where the verb lives.

## 4. The refusal contract

**Every refusal is a dictionary with exactly ONE key, `unavailable`,
carrying a reason string.** No data fields, ever. An empty pool and an
unobservable pool must never serialise to the same JSON.

```gdscript
var snap: Dictionary = observer.snapshot(now)
if snap.has("unavailable"):
    push_error("cannot observe: %s" % snap["unavailable"])
    return
```

The shipped reasons (`rust/src/nodes/observer.rs`, and
`rust/src/observe/reflect.rs` for the request checks):

| reason | when |
|---|---|
| `observer was never injected a level` | `inject` was never called, or called with `null` |
| `the injected level has been freed` | a scene reload. A freed node leaves its handle *looking* valid |
| `observer was never injected a camera — walls_to_eye and the camera group are measured from the eye` | snapshot only; the eye-free explainers keep working |
| `the injected camera has been freed` | as above |
| `the injected level carries no readable wave pool` | neither a `WaveCore` nor a shim with a `core()` accessor |
| `the observer stands in no physics world — …` | reflection only; the observer is outside a tree |
| `no such explanation request — never issued, already collected, or aged out` | see [§6](#6-the-physics-context-split) |
| `reflection request refused: speed / max_r / now / at-and-normal …` | a question whose numbers could only ever produce infinities |
| `the level's painted boxes and their ids do not line up` | `explain_oids` only. **Unreachable by construction** — the census carries exactly one id per box — and refused anyway rather than reported, because a truncated check that found no violations is a vacuous pass. Handle it; do not assume it cannot fire. |

**The restorer speaks the same one key**, deliberately: a refused restore
and a refused snapshot read the same way to the agent holding them, and two
spellings of "no" is one more than a caller can be asked to parse
(`unavailable()` is shared, `rust/src/nodes/observer.rs`). Its own reasons
add the write side's handles and the header:

| reason | when |
|---|---|
| `restorer was never injected a level` / `the injected level has been freed` | as the reader's, and for the same reason: a freed node's handle still looks valid, and writing through it would take the game down with the restore |
| `restorer was never injected the hero` / `…the hero body — the viewmodel clocks live there` / `…the observer — the proof is its capture` (plus each `has been freed` twin) | a restore that cannot prove itself must not claim to have happened |
| `the blob is capture format N, and this build restores format M` | [§10.1](#101-the-format-and-the-hash). Both sides named — "wrong version" without the two numbers sends the reader to find out which is which |
| `the blob was captured in <path> and this game is running <path>` | restoring into a different map is a refusal, not a divergence |
| `the blob carries N cats and this level has M` / `…N sound sources and this level has M` | the lists are positional |
| `the blob's source <name> stands where this level has <name>` | identity is checked, not assumed: same count, different names would write the fan's appointment onto the radio |
| `restore diverged at <dotted.path> — the blob and the restored world disagree` | the proof failed, and it names the field ([§11](#11-the-restore-transaction)) |
| `field <dotted.path>: <what went wrong>` | the codec's own refusals, before a single handle is fetched — `field slots[0].kind: expected a whole number`, `field cats[0].tail: expected 5 entries, found 4`. The opening is one literal in one helper (`fault`, `rust/src/nodes/observer.rs`), so grep for it rather than re-deriving it |

Two of the reader's refusals are worth dwelling on.

**The camera is not optional equipment for a snapshot.** How many walls
stand between the hero and a source, and where the eye itself stands and
looks, are measured *from the eye*. Without one the observer would have to
invent an eye at the origin — and a plausible wrong number is the most
dangerous answer of all. This is the one rule, not an exception to it.

The standing image (`source_volume`/`source_muffle`) is **not** one of those
quantities, and the reason string does not claim it is: both halves are read
straight back off the source's own
limbs and would be reportable with no camera in the scene at all. They are
refused along with everything else purely because a snapshot is
all-or-nothing by design. A refusal that misnames its own cause sends a reader
hunting the wrong system, which is the same failure this layer exists to
prevent, one level up.

**A freed level was worse than a crash.** Reading through a dangling handle
did not panic: it returned a full, well-formed dictionary of data from freed
memory. Silent wrong answers. Both `live_level()` and `live_camera()` check
`is_instance_valid()` on every single call, and
`test_a_freed_level_refuses_rather_than_crashing` pins it.

**A refusal is not a hint about the world.** "The fan struck nothing" is a
fact about the room; "I stand in no physics world" is a fact about the tool.
The layer never lets you mistake one for the other.

## 5. The `unknown` grammar

A refusal covers the whole call. For a **single field** that cannot be
observed, the grammar is different and stricter:

> **The key is OMITTED from the dictionary, and its name is pushed into the
> snapshot's `unknown` array.** It is never reported as zero.

Zero is a value this game can genuinely be in. A flicker of 0.0 is a mood; a
`source_muffle` of 0.0 is a source walled to silence. Reporting either as
zero when it was in fact never pushed would be exactly the vacuous pass the
layer exists to prevent.

Today's five members:

| name in `unknown` | meaning |
|---|---|
| `flick` | the world skin's material could not answer `u_flick` — an unbound skin, or a level no frame has ever run over |
| `sources[N].source_volume` | source `N`'s limbs have never been pushed a `u_source_volume`, because no frame has driven `tick_sources` yet |
| `sources[N].source_muffle` | the same for `u_source_muffle`. The two halves are pushed together by one call (`SourceRig::set_image`), so one absent and the other present is a bug — which is why each is named independently rather than averaged into one flag |
| `sources[N].next_emit` | source `N`'s cadence gate is holding no appointment it can keep — a non-positive or non-finite interval, or a source that never built. The stale date it is sitting on would read as a real one |
| `hero` | no player was injected, the injected player has been freed, or its camera has not been built — a pitch invented for an eyeless hero would be a guess, so the group is all-or-nothing ([§3.1](#31-snapshot)) |

Internally the marker is `f64::NAN` — the one value the uniform can never
legitimately hold — and the boundary converts it to an absent key plus an
`unknown` entry. NaN never crosses the wire, because `JSON.stringify` would
render it as `null`, which reads as a missing field rather than as an error.

**Consumers must be told:** `snap["flick"]` on an unobservable field raises
a GDScript *invalid key* error rather than returning `0.0`. That is
deliberate. A consumer that cares reads `unknown` first, or uses
`snap.get("flick", …)` with an explicit default it chose. Failing loudly at
the reader is the intended behaviour; do not "fix" it by defaulting the key
into existence at the boundary.

**This grammar is a SNAPSHOT's, and a capture has none of it.** There is no
`unknown` key in a blob and no omitted field in one: the first group that
cannot be read refuses the whole artifact ([§3.5](#35-capture)). The two
rules point the same way — never report a guess — and differ only in what a
gap costs. A report with a hole is still a useful report; a world with a
hole restores as a different world.

## 6. The physics-context split

The reflection explainer is the only verb that cannot answer immediately,
and the surface says so rather than hiding the latency.

```gdscript
var id: int = observer.request_explain_reflection(at, normal, max_r, speed, max_echoes, now)
# ... one physics frame passes ...
var ex: Dictionary = observer.take_explanation(id)
```

**Why it cannot be synchronous:** the fan is cast with real physics rays,
and `PhysicsDirectSpaceState3D.intersect_ray` is legal **only inside the
physics tick**. This is the same constraint that makes `UnseeingPlayer`
queue its waves rather than emit them where they are decided. So the
observer books the question, `_physics_process` casts it, and a second call
collects it.

### The lifecycle

| call | returns |
|---|---|
| `request_explain_reflection(...)` | an `int` id — **always**, even for a request that is already known to be unanswerable |
| `take_explanation(id)` before the tick | `{"pending": true}` |
| `take_explanation(id)` after the tick | the explanation, **exactly once** |
| `take_explanation(id)` again | `{"unavailable": "no such explanation request — never issued, already collected, or aged out"}` |

Two refusals are issued **at once**, inside `request_explain_reflection`,
rather than promised to a frame: a request whose numbers could only produce
infinities (non-finite or non-positive `speed`/`max_r`, non-finite `now`,
non-finite `at`/`normal`), and an observer standing in no physics world. A
caller left polling `pending` forever could not tell either of those from a
frame that simply has not run yet.

### The memory bound, and what it costs you

`EXPLANATION_MEMORY = 32` (`rust/src/observe/reflect.rs`) caps **both**
halves of the ledger — questions waiting on a tick, and answers waiting to
be collected. A debugging loop that requests and never collects must not
grow without bound inside the running game.

**The consequence is real and unsignalled.** A client that fires more than
32 requests before collecting will have the oldest answers aged out, and the
refusal it gets back names three causes at once — never issued, already
collected, aged out — with no way for the asker to tell which occurred. If
you are driving this in a loop, collect each id before requesting the next,
or keep the in-flight set under 32.

### Reading the answer

The counts form a **total ledger**, and the cargo tests pin the identities:

```
rays_cast    = rays_missed + rays_struck
rays_struck  = self_surface_drops + merged_into_cells + cells_found
cells_found  = dropped_past_budget + clusters_kept
```

The dictionary carries these sixteen keys, and nothing else:

| key | meaning |
|---|---|
| `request_id` | the id you collected with, echoed back so an answer read out of a log identifies itself |
| `at` / `origin` / `normal` | where the sound is born, and where the rays actually start — `at` lifted by `clustering::RAY_ORIGIN_LIFT` off the surface |
| `reach` | how far each ray may travel, `min(max_r × 0.8, 6.0)` (`rust/src/clustering.rs`). **The commonest answer to "why did that wall stay silent" is that it stands past this.** |
| `fan_size` / `rays_cast` | the nominal fan (`ray_fan::RAYS` = 26) and what survived the hemisphere cull |
| `rays_struck` | rays that hit something within `reach` |
| `rays_missed` | reached full length, found nothing — silence with no wall behind it |
| `self_surface_drops` | vetoed as the sound's own birth surface |
| `merged_into_cells` | lost a 0.9 m cell (`clustering::CLUSTER_CELL`) to a nearer hit |
| `cells_found` | distinct cells that survived to be ranked, **before** the budget |
| `budget` | the caller's `max_echoes`, clamped as the engine clamps it (`clustering::echo_budget`: non-positive becomes 0) |
| `dropped_past_budget` | ranked past `budget` and never scheduled |
| `clusters_kept` | how many would actually be scheduled — the length of `points` |
| `points` | what would actually answer: `point`, `dist`, `at_t`, `gain_fraction`, nearest first |

Four different silences, four different bugs, four different fixes — which
is exactly why they are four separate keys rather than one "no echo" flag.
`gain_fraction` is the fraction of *any* primary's gain that survives to
that point, because the question carries a unit gain and the falloff law is
linear in gain.

The cast is **not mirrored** from the engine's — it *is* the engine's. Both
`WaveCore::emit_reflecting` and the explainer call the one
`cast_reflection_fan` in `rust/src/ffi.rs`, so a collision mask, an
exclusion, or a changed query added for the game cannot leave the
explanation sampling a world the engine stopped sampling.

## 7. Observation never mutates

Every entry point takes `&self` or plain values. Nothing emits a pulse,
schedules an echo, or moves a node.

The reflection explainer is where this could most easily have gone wrong:
asking *why a wall did not answer* must not itself schedule the echoes it is
asking about. Its hits go into a local vector and then into the pure
explainer; the game's `EchoQueue` is never touched.
`test_explaining_a_reflection_schedules_no_echoes` pins it — and it loads
the echo book with real appointments first, so the assertion is not a
vacuous `0 == 0`.

`explain_eviction` is the same discipline in a different shape: it re-derives
the plan rather than calling `emit` to find out.

**Capture is a read too, and it is pinned as one.** It touches more systems
than any other verb — the pool, the echo book, every source's gate, the
hero, the viewmodel, every cat's mind — and a capture that advanced a
cadence, drained an echo or drew from an RNG would leave the world it was
supposed to record. `test_capture_never_mutates`
(`game/tests/restore_test.gd`) snapshots either side of a capture and
compares the echo count, the live-slot count and every source's appointment;
it also asserts the capture did not **refuse**, since a refused capture
reads nothing and would pass the comparison trivially.

**`WaveRestorer` is the one node in this layer that writes**, and it is not
an exception to this rule so much as the other half of it: the reader never
writes, the writer never reads — its proof is the *observer's* capture, not
its own read-back ([§11](#11-the-restore-transaction)).

## 8. The three transports

One `#[func]` surface, three ways to reach it. Nothing is duplicated per
transport.

| transport | status | what it is for |
|---|---|---|
| **gdUnit4, headless** | **shipped and in the gate** | `game/tests/observer_test.gd` builds a level, drives the clock by hand, and asserts on structured facts. Runs in `ci/pipeline.sh`. |
| **godot-mcp, live in-session** | **not in the repo** — see below | freeze the clock, inject input, step exact frames, then ask. The intended primary loop for interactive debugging. |
| **on-demand dump scene** | **NOT BUILT** — Plan 2 | windowed, GPU, NDJSON traces into `game/reports/`. |

### The headless gate

Snapshot and Explain run fully headless — no window, no GPU, no frames
rendered. That is the whole reason the state layer was built before the
pixel layer. Digest could not run here even if it existed, for the same
reason `tools/probe_visibility.sh` sits deliberately outside the pipeline:
headless renders nothing.

### The rendered gate

`tools/probe_visibility.sh` is the pixel-side sibling of everything above:
five probe scenes on a real GPU, run **on demand and deliberately outside
`ci/pipeline.sh`**. It writes `game/override.cfg` for a fixed 1280×720
window (the only way to beat the fullscreen project setting; the file is
removed however the script ends, and a pre-existing one is refused rather
than clobbered), seeds with `UNSEEING_SEED=1` — **never** `UNSEEING_DEMO`,
whose scheduled tap fires near the sample points — and runs every scene
TWICE under the warm-boot law: the first boot after a shader edit compiles
subtly different GL programs than every boot after it, so only a reproduced
verdict counts. The scenes, in run order:

| scene | what it measures or gates |
|---|---|
| `channel_probe` | the FORMAT question: the data channel is RGB10_A2, measured by writing two values one candidate step apart and amplifying their difference inside the shader, where the precision still exists. Gates that the one step the renderer derives its tolerance from (`WaveCore.channel_worst_step`) separates at every base it can reach |
| `platform_probe` | RESOLUTION: a nine-band spatial ladder of step sizes, base sweeping down the frame, so ONE screenshot answers every step at every base — the same scene is screenshot-driven on the web (`tools/measure_web_platform.sh`). The smallest step that survives everywhere is **1.25 nominal codes** on Mesa/AMD, which is what `render/channel.rs` pins as `WORST_STEP_CODES`. This replaced the old seventeen-base sweep, whose subsample missed the two bases in 649 where a nominal 10-bit step collapses |
| `tap_error_probe` | ACCURACY, a different question: how far ONE value moves through the channel, swept dense across it. Prints the safe floor per tolerance — the measurement `TRANSFER_FLOOR` = 0.4484 (`render/channel.rs`) records, and the reason distance is packed into `[SAFE_FLOOR, 1]` rather than `[0, 1]` — and **gates live** that a usable band exists and that the worst in-band error stays inside the composed reconstruction guard, read through the `recon_guard_codes` door rather than pasted |
| `depth_texture_probe` | the depth texture is LIVE on desktop GL and an always-on-top fragment reads back inside the acoustic-image band (`SOURCE_BAND` = 1e-3, `render/depth.rs`), so the hearing pass may OR a depth test with the wall-table inference. WebGL2 is still unmeasured, which is why the OR degrades to the old inference and never to worse |
| `occlusion_probe` | the wall law on actual pixels: **eleven checks** — deltas across the fan's own voice, ratios of its standing image, and one absolute window — with positive controls on both sides (the same voice that must light nothing through the divider must light its east face, and the shell that must not cross into the hero's air must be drawn in its own room), at points whose crossing counts `explain_ray` vouches for. Proven to fail against the pre-fix shell law (0.043 against a 0.02 floor); the tapped-wall flare the reporter saw hard-gates here as well |

The numbers those gates turn on are served through **contract doors on
`WaveCore`** (`rust/src/ffi.rs`) — one derivation read from both ends, in
the same spirit as `ray_fan_size()`, so no probe or suite carries a pasted
literal that goes stale when a constant is retuned:

| door | serves | who reads it |
|---|---|---|
| `dist_safe_floor` | `render::channel::SAFE_FLOOR` = 459/1023 — the bottom of the band distance is packed into, at or above the measured `TRANSFER_FLOOR` by less than one code, leaving `BAND` = 55.1% of the channel | `shader_contract_test` holds the GLSL twin `DIST_SAFE_FLOOR` against it; `tap_error_probe` scopes its in-band measurement above it |
| `dist_recon_bias` | `render::channel::quantum` at the shipped `DIST_PACK_RANGE` — the one-quantum (0.0887 m) pull toward the eye that `probe_distance` applies to every reconstructed wall-test endpoint, in both languages | `shader_contract_test` holds the GLSL `DIST_RECON_BIAS` derivation against it |
| `recon_guard_codes` | `render::channel::guard_codes` — the composed guard, bias plus `sight::RECT_SHRINK` = 0.05 at the band's gain: **1.955 codes** at the shipped constants, against a recorded worst in-band error of 1.6 | `tap_error_probe` gates its live measurement against it |
| `silhouette_knee` | `render::silhouette::SilhouetteKnee::shipped()` — the outline knee **in metres** of depth step (0.48, 1.2), pushed as `u_sil_knee` | `wiring_test` holds the pushed uniform against the derivation; `shader_contract_test` pins the unit |

### The live loop

The cycle is fixed, and freeze-then-step is what makes it trustworthy —
without it the state moves between the tap and the snapshot:

```
freeze          the clock stops; observation cannot race logic
input           tap / walk — the hero makes a sound
step N frames   advance exactly, deterministically
snapshot(now)   the state vector, as JSON
explain_*(…)    why, when the snapshot is not enough
capture(now,…)  the whole instant as a restorable value, when you want it back
screenshot      LAST RESORT ONLY
```

**A captured instant is a checkpoint, not a report.** Write the blob to a
file and a later session — or the next leg of the same investigation — can
put the world back into it with `UnseeingGame.restore_blob` and try a different
input from the same starting state, instead of replaying two hundred frames
and hoping they land the same way ([§10](#10-the-blob),
[§11](#11-the-restore-transaction)). The freeze is already the loop's first
move, which is exactly the condition a restore needs.

**The godot-mcp addon itself is untracked by design, and the guards that
keep it out of a shipped artifact are in place** (commit `750d161`):
`.gitignore` carries the `game/addons/godot_mcp/` rule
(`tools/package_engine_bundle.sh` ships the designer editor bundle by a raw
`git archive`, unfiltered by `export_presets.cfg`'s own `addons/*`
exclusion, so a committed dev addon would ride straight into a designer's
live editor project; `ci/vendor-gdunit4.sh` separately governs
`game/addons/` on the assumption that gdUnit4 is its only tenant),
`test/repo_hygiene.sh` enforces it from both directions — nothing tracked
under the path, and the ignore rule itself still present — and the live
loop is documented in `docs/superpowers/mcp/godot-mcp-loop.md`. The
transport story holds even without the addon installed: `WaveObserver` is
an ordinary node any GDScript one-liner can call, so the same calls run
from a test, from the remote debugger, or from a scratch script. See
[Engineering — Debug Tooling Install](Engineering-Debug-Tooling-Install)
for workstation setup.

**The loop's input leg is first-class and headless now.** Three scripted
entry points drive the hero's REAL input paths (`rust/src/nodes/player.rs`),
so a scripted run exercises what a player exercises instead of teleporting
state around it:

- `player.tap()` — the scripted twin of the left click: sets the same
  queued-intent flag, so the tap executes next physics tick through the full
  aimed/rest/swish decision tree and the 0.15 s cooldown. (`queue_wave()`
  remains a wave *faker* that bypasses the tree — never use it to simulate
  the player.)
- `player.look(relative: Vector2)` — one mouse-motion's worth of look, by
  the exact captured-mouse law (`MOUSE_SENS` scaling, `PITCH_LIMIT` clamp);
  the capture gate stays at the event handler, which is about cursor
  ownership, not rotation.
- movement — `Input.action_press`/`action_release` on the runtime-registered
  `move_*` actions (call `UnseeingPlayer.ensure_actions()` first in a bare
  scene; `Input.parse_input_event` alone does NOT propagate headless).

**A screenshot is the last resort**, taken only when a structured
observation contradicts itself — and, until the pixel layer exists, when the
question is genuinely about the shader ([§1](#1-the-one-rule-and-the-one-thing-this-tool-cannot-do)).

## 9. Determinism: `--fixed-fps`

`UnseeingGame` (`rust/src/nodes/game.rs`, `advance_clock`) accumulates the
clock from **real frame deltas**.
The clock is simulated, never wall time — but it is a function of how long
each frame actually took, so two runs of the same scenario do not produce
bit-identical clocks.

Any run whose snapshots will be **compared across runs** must therefore boot
with `--fixed-fps`, which makes Godot report a constant delta and turns the
simulated clock into an exact function of the frame index. Without it,
diffing two traces compares a frame against a slightly different frame and
every number drifts a little, which is indistinguishable from a real
regression.

The recipe is now pinned and GATED (2026-08-11, the reproduction
substrate). `tools/determinism_probe.sh`, run from `ci/pipeline.sh` between
the unit tests and the export, boots the real main scene twice, headless,
with `UNSEEING_SEED=1` and `--fixed-fps 60`, runs 240 frames each
(`now = 4.0` exactly — several source beats, cat paw taps, flicker jitter),
and demands both boots print the identical md5 of the snapshot JSON
(`game/tests/probe/determinism_probe.gd`). A missing hash line is a
failure, never a pass; the probe refuses an unseeded run outright.

The seed is its own switch: `UNSEEING_SEED` (or `?seed` on web) seeds the
flicker WITHOUT arming the 4-second demo tap that would contaminate the
pool; `UNSEEING_DEMO`/`?demo` still seed too (`rust/src/nodes/game.rs`,
`seed_armed`).

> ### ⚠ `JSON.stringify`'s full precision does not reach vectors
>
> The trap this gate had to dodge, worth knowing anywhere state is
> serialized: `JSON.stringify(d, "", true, true)` prints a **bare float**
> at full precision, but a `Vector3`/`Vector4` (and every packed vector
> array) serializes through its pretty-print — `"(1.0, 2.0, 3.0)"` — so a
> one-ULP drift in a vector component is invisible to the string while the
> same drift in a bare float changes it. Both probes therefore decompose
> every vector into bare-float arrays (`canonicalize()`, owned by
> `determinism_probe.gd` and copied verbatim into `restore_probe.gd`)
> before stringifying.
>
> **That duplication is pinned, not trusted.** Two probes that hash a
> snapshot differently print two numbers that do not mean the same thing,
> so `test/repo_hygiene.sh` — the pipeline's first and cheapest stage —
> diffs the two copies between their `# canonicalize-mirror: BEGIN/END`
> markers and fails on any drift. The markers deliberately bracket the
> **code only**: the doc comments above each copy are allowed to differ.
> A gdUnit suite proving the two byte-identical would need a live Godot
> runtime; this is the POSIX half of that guarantee, and it runs on every
> invocation.
>
> **And a third loss sits under the same stone: Godot's float *reader* is
> lossy too.** Its writer is not round-trip exact even at `full_precision`
> (1/60 is written `0.016666666666666666` and read back one ULP away), it
> drops the sign of `-0.0`, and `String.to_float` reads `"NaN"` as zero —
> all measured on this build. The capture blob is the reference discipline
> for anything that must survive exactly: `rust/src/reproduce/blob.rs`
> hashes float **bit patterns**, and `rust/src/nodes/observer.rs` keeps
> every float off JSON's number syntax entirely
> ([§10.2](#102-the-json-boundary-and-its-three-hazards)).

The warm-boot law from [Build, Test, Deploy §8](Engineering-Build-Test-Deploy)
applies unchanged: two runs, and only an agreeing pair counts. NDJSON trace
files remain Plan 3 territory; a gdUnit4 suite still drives the clock by
hand and compares within one run.

**Determinism is what makes reproduction possible, and it is a
PRECONDITION of it, never a property it proves.** A restored world lives
the same future only because the same build, the same seed and
`--fixed-fps 60` give it the same frame-by-frame arithmetic; the restore
gate below rides on that and would report a physics-reproducibility finding
as an omission if it ever stopped holding.

## 10. The blob

**One rule, and everything in this section falls out of it: a blob is a
WORLD, and the only thing that can say two worlds are the same world is a
hash over EVERY captured field.** "We restored almost everything" must not
be able to pass as "we restored it" — so the hash covers the lot, and when
two hashes disagree, `first_divergence` names the field rather than handing
back a number that merely differs.

The law is pure and cargo-testable with no Godot:
`rust/src/reproduce/{mod,blob}.rs`. The boundary that fills those structs
from live nodes and spells them for a file is
`rust/src/nodes/observer.rs`.

### 10.1 The format, and the hash

`canonical_bytes(&CaptureState) -> Vec<u8>` writes the state as fixed-width
little-endian bytes:

| datum | bytes |
|---|---|
| `f64` | its **bit pattern** — `to_bits()`, never `to_string()` |
| `f32` (every vector lane) | its bit pattern at its **real width**; widening to f64 first would be a second representation to keep in sync |
| `u32` / `i32` / `u64` / `i64` | little-endian, at their own width |
| `bool` | one byte |
| `String` | u32 byte length, then UTF-8 — so `"ab" + "c"` and `"a" + "bc"` cannot encode alike |
| any variable-length run | a u32 element count first (`echoes`, `sources`, `cats`, `queued_waves`) |
| the 64 pool slots | **no length prefix** — the arity is fixed by the pool's own contract (`pulse_pool::MAXP`) |
| an enum | a u32 discriminant, then that variant's payload: `Roam = 0` (tx, tz), `Pause = 1` (left), `Sit = 2` (left). The discriminant comes first and fixes the payload's width, so a paused cat and a sitting cat with the same countdown cannot encode alike |

`state_hash` is `fnv1a64` over those bytes (offset basis
`0xcbf29ce484222325`, prime `0x100000001b3`), **hand-rolled** because the
hash must be identical on every run and every platform of one build and
std's `DefaultHasher` is neither. It is not cryptographic and is not meant
to be: it detects drift, not adversaries, and it is pinned against the
published FNV vectors for `""`, `"a"` and `"foobar"`. On the wire it is 16
hex characters (`hex64`).

**The bytes are never parsed back — only hashed and compared** — so the
format owes a reader nothing: no tags, no separators, no self-description.
It owes exactly two things. That *every field reaches the bytes* is pinned
field by field ([§10.4](#104-the-two-pairs-of-twin-walks)). That *no two
different states reach the same bytes* is a property of the LAYOUT rather
than of any test: a length before every variable run and a discriminant
before every enum payload mean no boundary inside the stream can shift.

**`FORMAT_VERSION` (`rust/src/reproduce/mod.rs`, currently `1`) lives
INSIDE the hashed bytes, as the first field.** So the hash of an old blob
cannot collide with the hash of a new one by construction, and a stale blob
restored into a newer build fails as a version refusal instead of as a
mystery divergence twenty fields deep. Bump it whenever the encoded layout
changes — a field added, removed, reordered or retyped, an enum
discriminant renumbered, **or a fixed arity changed**: `pulse_pool::MAXP`
(64), `cat_body::TAIL_N` (5) and `cat_gait::LEGS` (4) are all part of the
layout, and a blob written under a different one would decode its own
fields at the wrong offsets.

> ### ⚠ The lists are compared POSITIONALLY — whoever fills a blob owes it a stable order
>
> `sources`, `echoes`, `cats` and `queued_waves` are encoded and compared
> entry *i* against entry *i*, because that is the only ordering the blob
> can see. Two captures of one unchanged world that walked the scene in
> different orders would hash differently and diverge at
> `sources[0].name`, and the restore gate would report a bug that is not
> there. **Scene-tree order satisfies this; a hash map's iteration order
> does not.** The restore side matches sources by NAME on top of that
> ([§11](#11-the-restore-transaction)), which turns a reordered scene into
> a named refusal rather than a silently transposed appointment.

**Floats are compared by bits, and that is stricter than `==` in both
directions.** NaN equals itself — a cat that never beat carries one in
`presence_next`, and it is not a divergence — while `-0.0` differs from
`0.0`, because a velocity whose sign flipped IS a different world.
`CaptureState` is therefore deliberately **not** `PartialEq`: a derived
`==` would disagree with both the hash and the divergence walk, in both
directions.

### 10.2 The JSON boundary, and its three hazards

A blob's destination is a **file**, and it gets there through
`JSON.stringify` / `JSON.parse_string`. Three losses were measured against
this exact Godot build, and each of them silently breaks a bit-pattern
hash:

| # | hazard | consequence |
|---|---|---|
| 1 | `JSON.stringify` renders `Vector3`, `Vector4` and every packed vector array through Godot's **pretty-printer** — `"(1.5, 2.5, 3.5)"` | they come back as Strings, and a one-ULP drift inside one never showed in the text at all |
| 2 | `JSON.parse_string` returns a **float for every number** | a 64-bit integer past 2⁵³ comes back corrupted without a word — a cat's PCG position, or the flicker's stream position |
| 3 | Godot's own float formatting is **not round-trip exact** even with `full_precision` | 1/60 is written `0.016666666666666666` and read back one ULP away; `-0.0` is written `0.0` and loses a sign the hash counts; NaN has no JSON spelling at all (`stringify` substitutes `null` and warns) |

So the format's one rule is: **nothing that must survive exactly crosses as
a JSON number.**

| datum | how it crosses |
|---|---|
| every float — f64 fields and f32 vector lanes alike | decimal **text that Rust wrote and Rust reads**. Rust's `Display` is the shortest decimal that round-trips and its parser is correctly rounded, so the pair is exact for every finite value, both signed zeros, the infinities and NaN — and it stays readable to a human, which a hex bit pattern would not |
| every 64-bit integer | text: the cat's two PCG words as **exactly** 16 hex characters (length and hex-digit-ness are checked before parsing, so a hand-edited `"1f"` or `"+1234…"` is refused with `field …: expected 16 hex characters`, the message the reader was always promised), the flicker's stream position as decimal, the state hash as 16 hex characters |
| small integers — a format version, a pulse kind, a footstep side, an echo budget | plain JSON numbers. They are far inside 2⁵³ and exact there |
| Godot vector types | **never**. A vector is an array of float text, and a fixed run of vectors an array of those |

**The one deliberate narrowing:** a NaN's sign and payload do not survive —
every NaN is written `"NaN"` and read back as the canonical `f64::NAN`
(`canonical_nan`). That is chosen, not overlooked. The only NaN this state
can hold is the "no appointment" marker, which is that exact pattern; and
if a future field ever carried a different one, the loss is **loud** rather
than silent, because the hash compares bit patterns and the round-trip test
would name the field.

The reader is generous about integer spelling and **nothing else**: an int
field accepts an exactly integral float (a blob may be hand-edited, and
GDScript will happily write `3.0`), while a fractional pulse kind, a
missing key, a wrong type, a short array or an unparseable word is an error
naming its dotted path. **There is no default anywhere in it** — a
defaulted field would be restored as whatever the scene happened to be
holding, and the re-capture would then read the same default back and pass.

Every one of those refusals opens with the literal word **`field`** —
`field cats[0].brain.rng_state: expected 16 hex characters` — composed in
one helper (`fault`) rather than at each of the seventeen sites that raise
one. The word is deliberately an ordinary word and **not** a class name:
`ci/boot_error_pattern.sh`'s `BOOT_ERROR_PATTERN` is the list of classes
that refuse to *boot*, gated by `test/ci_boot_error_gate.sh`, and a refused
blob field is a value handed back to the caller that asked for it, not a
node coming up half-wired. The one exception is the **env group** handed
straight to `capture()`, which wears the `the env group is missing or
malformed: <key>` grammar instead of a dotted path, because the reader who
has to fix it is looking at `UnseeingGame::capture_env` rather than at a file.

### 10.3 The env contract

Nine fields of a blob belong to no subsystem the observer is injected
with: they are the composition root's own state — `UnseeingGame`'s fields
(`rust/src/nodes/game.rs`) since the switchover carried `main.gd` into the
engine layer — so no injected handle can reach
them. `UnseeingGame::capture_env()` produces them and
`UnseeingGame::apply_env()`
puts them back — the same nine, in the same shape.

| key | what it is |
|---|---|
| `now` | the simulated clock every pulse, cadence and appointment in the blob is dated against |
| `demo_checked`, `demo_armed`, `demo_next` | the dev demo tap: whether the once-only arming check at 0.5 s has run, what it decided, and its next appointment |
| `flicker_t`, `flicker_level`, `flicker_drop_until`, `flicker_next_drop` | the flicker envelope's own clock, current level, running-dropout end and countdown to the next |
| `flicker_rng_state` | Godot's `RandomNumberGenerator.state`, carried verbatim — a stream POSITION, never arithmetic |

The flicker is not decoration for this purpose: it draws from its own
stream **every frame**, so a restored world whose flicker RNG sits one draw
behind diverges from the original on the very next frame, silently and
forever.

> ### ⚠ The env comes from `env_of`, and nothing may read a float out of a blob by hand
>
> `WaveObserver.env_of(blob) -> Dictionary` parses the blob's env group and
> hands back **native** values — real floats, a plain int for the stream
> position — that `apply_env` only has to assign. The shipped caller is
> `UnseeingGame::restore_blob` itself now, but the rule binds every
> GDScript probe or suite that touches a blob just as hard, because
> GDScript cannot do the text-to-float step without losing bits: measured
> on this build, `String.to_float` is not correctly rounded (it reads
> `"0.016666666666666666"` back one ULP from 1/60), drops the sign of
> `"-0"`, and reads `"NaN"` as zero — hazard 3 again, from the other side.
> An `env_of` that cannot parse refuses with the one key and the offending
> path, exactly like every other boundary here.
>
> The env group handed *to* `capture()` travels the opposite road and is
> **native by design**: it is passed straight across the boundary in the
> same process, so rendering it as text on the way would be the very
> rounding this format exists to avoid. One parser reads both, told which
> spelling to expect (`Floats::{Native, Text}`).

### 10.4 The two pairs of twin walks

The field list is walked four times, in two adjacent pairs, and each pair
is one contract wearing two faces:

| pair | file | the two faces |
|---|---|---|
| **hash / diff** | `rust/src/reproduce/blob.rs` | `encode` turns every field into bytes; `first_divergence` names the first field that differs, **in the encoder's own walk order**, as a dotted path — `slots[12].t0`, `cats[0].brain.rng_state` |
| **write / read** | `rust/src/nodes/observer.rs` | `state_dict` writes the dictionary GDScript stringifies; `parse_blob` reads it back into a `CaptureState` |

**A field added to any capture struct must reach BOTH walks of BOTH pairs**
— in the encoder alone it would be hashed but never named; in the
divergence walk alone it would be named but never hashed, and a restore
that got it wrong would pass the hash gate.

> ### One field is spelled two ways, on purpose
>
> A queued wave's pulse class is `kind` in the struct — so a divergence
> reads `hero.queued_waves[0].kind` — and `type` on the wire, because
> `type` is the shipped `#[func]` vocabulary a snapshot's `queued_waves`
> already speaks and `queue_wave`'s callers already write. Neither was
> renamed to match the other; a comment sits at each end pointing at the
> other. Expect the two spellings when you read a refusal beside a blob.

**Three of those four walks are enforced by the compiler, not by a
comment.** Every helper opens with an exhaustive destructure and there is
no `..` rest pattern anywhere in `encode`, `first_divergence` or
`state_dict`, so a new field is an `E0027` in all three before any test
runs. The fourth — `parse_blob` — *cannot* be: it names keys, and a key it
forgets to name is a field it silently drops. The net under that one is the
round-trip test ([§12](#12-the-two-reproduction-gates)).

The tests behind the compiler:

- **`every_field_reaches_both_walks`** — a **110-row** table, one row per
  leaf field, each a perturbation that touches that field and nothing else,
  hand-derived from the capture structs rather than read back off the
  encoder. Each row must move the hash (or the encoder never saw the field)
  **and** be named by `first_divergence` under exactly that path (or the two
  walks read different field lists). The table dedups its own paths first: a
  duplicated row quietly tests one field twice and another never.
- **`the_fixture_encodes_to_its_layout`** — the fixture's canonical size,
  **5407 bytes**, hand-derived from the layout. It is the tripwire for a
  format change that reached the walks without reaching the tests: a new
  field moves this number, which forces its row into the mutation table
  rather than letting it ride along unexercised.
- **`one_ulp_in_one_slot_changes_the_hash`**, `a_version_bump_can_never_false_match`,
  `zeros_and_nans_are_compared_by_bits`, and
  `a_dropped_element_cannot_hide_behind_the_bytes_that_remain` — a pairing
  walk that forgot to compare list lengths first would read an empty echo
  book as identical to a book with one appointment in it.

The fixture itself is built to make omissions visible: every field a
**distinct** non-default literal (two fields sharing a value hide both an
omission and a transposition), every `Vec` two elements long, the live pool
slots at **12 and 63** so a walk that reads only slot 0 or stops one short
is caught, and the first cat's `presence_next` the shipped NaN.

## 11. The restore transaction

`WaveRestorer::restore` walks the subsystem doors in **one fixed order**,
refusing at the first step that cannot answer:

| # | step | why here |
|---|---|---|
| 1 | **Parse** the blob, with the observer's own `parse_blob` | a malformed file is refused with its dotted path before a single handle is even fetched |
| 2 | **Header** — format version, then the level scene | both cheap, both fatal, both checked before a field is written, and both naming *both* sides |
| 3 | **Pool and echo book**, through one core handle and one door (`WaveCore::restore_state`) | they are one state: an appointment in the book fires INTO the pool, so a book restored without its pool schedules reflections of waves nobody remembers |
| 4 | **The hero** — body transform and velocity, eye pitch, the cane's clocks, the wave out-tray, the viewmodel. **The CLOCK lands here** (`player.tick(env.now)`) | everything dated against the clock is placed afterwards |
| 5 | **The cats**, positionally | the blob encodes them in scene order |
| 6 | **The sources' appointments** — *after* the clock | the whole point: a cadence gate re-pinned before `now` moved would be measured against the old instant, and the jumped-clock law (one beat per jump, `rust/src/sound_source.rs`) would buy each source **one spurious beat** on the very next frame |
| 7 | **The proof** | below |

The doors themselves live in the modules that own the state — the layer
adds no law of its own:

| door | file |
|---|---|
| `PulsePool::from_slots` / `EchoQueue::from_pending`, joined by `WaveCore::restore_state` | `pulse_pool.rs`, `echo_queue.rs`, `ffi.rs` |
| `SoundSource::restore_appointment` (a **required** trait method) → `SourceRig::restore_cadence` → `Cadence::restore` | `nodes/source.rs`, `sound_source.rs`, and each source node |
| `WaveCat::restore_state` → `CatBrain::restore`, `CatGait::restore`, `Tail::restore`, `Cadence::restore` | `nodes/cat.rs`, `cat_brain.rs`, `cat_gait.rs`, `cat_body.rs` |
| `HeroBody::restore_vm` → `Viewmodel::restore` | `nodes/hero.rs`, `viewmodel.rs` |
| `UnseeingPlayer::set_eye_pitch`, `clear_wave_queue`, `queue_wave`, `restore_tap_queued` | `nodes/player.rs` |

Three of those are worth their own line:

- **`restore_tap_queued` exists because `tap()` could not do the job.**
  The scripted tap only ever *sets* the queued-intent flag, so a blob
  captured with no tap pending could not clear one the live world was
  holding, and the transaction would refuse itself at `hero.tap_queued`
  over a difference it was able to fix. The flag travels as **data, both
  ways**; nothing else about a tap is decided here — the cooldown, the aim
  and the three voices still run on the physics tick exactly as a real
  click's would.
- **The wave out-tray is rebuilt, never appended to.** A restore onto a
  non-empty queue would emit the captured waves *and* whatever the live
  world had not drained yet.
- **A cat's `presence_next` may be NaN** — the cat that never beat — and it
  round-trips through `Cadence::restore(PRESENCE_EVERY, NaN)`, whose
  `next_at()` returns `None` again, exactly as it would have.

### The proof is the OBSERVER's capture

Step 7 asks `WaveObserver::capture_state` — the *same function the blob
came out of* — to read the world that was just written, and compares the
two states with `first_divergence`.

**A restorer that read the world back its own way would be proving that its
writer agrees with its reader**: a closed loop that passes with both of
them wrong about the same field. There is exactly one implementation of
"what this world is", and the proof goes back through it. The hash in the
verdict is the second capture's, for the same reason.

When it fails, the refusal names the field:
`restore diverged at hero.pitch — the blob and the restored world
disagree`. The eye's pitch is the field a hand-edited blob is genuinely
caught at, because the restore door clamps it to the same `PITCH_LIMIT` the
look law does (1.35 rad, `rust/src/nodes/player.rs`) — a blob asking for 99
radians restores as 1.35 and the re-capture disagrees with the file. A pool
slot could not stand in for it: the pool is verbatim storage in both
directions, so a tampered slot restores exactly and the world honestly
agrees with the blob.

> ### ⚠ A refusal from step 3 onward leaves the engine HALF-WRITTEN. Treat any refusal as fatal.
>
> Everything through step 2 refuses with the world untouched. From step 3
> on there is no rollback and there cannot be one — undoing a restore would
> need the same doors that just failed — so a refused verdict is fatal to
> the run, never a warning to carry on past. The probe that drives this
> gate exits non-zero and prints **no hash** on any refusal, because hashing
> a half-written world is hashing a world nothing ever lived in.
>
> The composition root does roll back the half it owns: `restore_blob`
> re-applies the previous env on a refusal, so a header refusal cannot
> leave the root holding the blob's clock and the blob's flicker — a world
> dated at an instant nothing else in it has ever been at.

### The composition root's half: `UnseeingGame::restore_blob`

A blob has two halves owned by different layers, and one call joins them
(`rust/src/nodes/game.rs` — carried verbatim from the retired
`main.gd::restore_blob`): freeze the tree first (state must not move
between the halves), ask the observer's `env_of` for the env group as
natives — or return its refusal untouched — keep the previous env for
rollback, `apply_env` the blob's, then hand the whole blob to the restorer
with `restore(blob, capture_env())`.

It restores whatever pause state it found rather than thawing
unconditionally — a restore inside the settings overlay's freeze must not
hand the world back to a menu that thinks it is still stopped. That is
pinned by `test_restore_preserves_the_trees_paused_state`, which enters
already paused and asserts the tree is still paused on the way out.

> ### The stored hash is checked HERE, and its refusal means "restored, then refused"
>
> The transaction deliberately does **not** read the blob's own `hash` key.
> It proves the world against the blob's FIELDS, so that a disagreement can
> be named at the field instead of shrugged at as a number — and the parser
> leaves it alone for the same reason, since rejecting it there would turn a
> tampered blob into "parse error".
>
> That leaves exactly one gap: a file edited or damaged in transit still
> parses, still restores, and still proves itself, because the world
> faithfully becomes whatever the file now says. (The pool is verbatim
> storage in both directions, so a tampered slot cannot show up anywhere
> downstream.) Only the stored hash knows the difference, so `restore_blob`
> compares it against the restored world's own and refuses naming both
> numbers.
>
> **This is a POST-WRITE refusal.** The world really was restored and is
> internally consistent; it is simply not the instant the artifact claims to
> hold. The env is therefore *not* rolled back under it — unlike every
> refusal that comes from the transaction.

## 12. The two reproduction gates

Two gates, and neither can see what the other sees:

| gate | where | proves | blind to |
|---|---|---|---|
| **Round-trip** | `game/tests/restore_test.gd` + `restore_transaction_test.gd`, in the headless gate | **serialization and writing**: everything the blob carries survives `JSON.stringify` → `JSON.parse_string` → parse, and a captured world restored into a world that has moved on becomes that instant again, field for field | **omission** — a field absent from both the capture side and the restore side agrees with itself forever, and every assertion signs off on it |
| **Advance-and-compare** | `tools/restore_probe.sh` + `game/tests/probe/restore_probe.gd`, a `ci/pipeline.sh` stage | **omission**: any state that influences the future but escaped the blob pushes the two histories apart | anything outside its 240-frame window, and anything that does not change the snapshot |

### Round-trip

`blob_round_trip_ok(before, after)` is the one door a suite can push both
ends through: it parses both dictionaries, returns the dotted path of the
first field the journey changed (`""` when nothing moved), and checks the
blob's own stored `hash` against the state it claims to describe — the only
place that key is ever verified on the read side. It names the **field**
rather than the symptom, because a hash that merely disagrees leaves the
reader to find which of five thousand bytes moved.

The transaction's headline case is
`test_round_trip_capture_restore_capture_is_exact`, and its fixture is
built to be hard: the world is allowed to **live on** between the capture
and the restore (30 frames), because a restore into the world it was taken
from proves almost nothing — every door could be a no-op and the hashes
would still agree. It also pins that there is something in the blob to get
wrong: live pool slots, echo appointments owed, and a wave in the hero's
out-tray. The out-tray is the fiddliest of those to catch at all: every
physics tick empties it, so the fixture queues its wave **last**, with no
frame after it.

### Advance-and-compare

Two processes, one blob, one number each:

```
leg A (capture)   boot seeded → live T=180 frames → write the blob → live N=240 → print RESTORE_HASH
leg B (restore)   boot fresh  → restore that blob at frame 1        → live N=240 → print RESTORE_HASH
```

Both legs run `godot --headless --fixed-fps 60 -s
res://tests/probe/restore_probe.gd` with `UNSEEING_SEED=1`; the script
demands the two hashes agree, and **treats a missing hash as a failure
rather than as agreement** — a leg that crashed or refused must never read
as a pass.

**The anchors are not interchangeable**, and that is the subtlety the probe
exists to get right: leg A's 240 frames run on from the LIVE state at frame
180, while leg B's run from the RESTORED state at frame 1. Each leg counts
its 240 from its own anchor, so both see the same number of physics ticks
and process steps in the same interleaving. Any other pairing compares two
different amounts of elapsed world.

**Shown to catch a real omission before being trusted**, twice:

| deliberate break | what happened |
|---|---|
| the cat restore loop commented out of `restorer.rs` | the gate failed with *no hash from the restore leg* (the probe refused, naming `cats[0].position.x`), and the gdUnit round trip failed first in pipeline order, naming `cats[0].brain.state.left`. That break is caught by the post-restore proof, so it exercises the **refusal** path |
| the cat brain's **PCG stream position reported as a constant** by capture and rebuilt as that same constant by restore — a TRUE omission, where both sides agree and no proof can see it | all 30 Godot-level restore and cat cases stayed **green**; only this gate failed, on the hashes (`59c126d6…` against `f56647e4…`). **That is the failure class nothing else in the pipeline can reach.** |

If it ever fails for real, that is a genuine omission **or** a
physics-reproducibility finding. Localize it with `first_divergence` and fix
the missing state; **never widen the gate.**

## 13. What is NOT built

The state layer and the reproduction loop's capture/restore half both
shipped. **The pixel layer does not exist.** No file, no stub, no partial
implementation. Specifically absent:

- `rust/src/observe/digest.rs` and `digest::reduce(...)` — the **structured
  reduction** of a pixel buffer to facts
- the windowed **dump scene** and its NDJSON capture into `game/reports/`,
  with a decimation interval in the header
- the **general comparison** that would close the shader gap in
  [§1](#1-the-one-rule-and-the-one-thing-this-tool-cannot-do): a probe
  asserting rendered pixels against `explain_ray`'s prediction per ray.
  The rendered gate's occlusion probe ([§8](#8-the-three-transports)) pins
  eleven hand-chosen readings at points the oracle vouches for, which is
  the narrow form of this; the structured form is still absent
- lit fraction, per-oid pixel counts and bounding boxes,
  silhouette-versus-crease run counts, and melted-pair detection **from
  pixels** (`explain_oids` detects melted pairs from *geometry and ids*,
  which is a different and weaker claim)
- **expected-but-unseen** reporting: an object id present in the level but
  absent from the frame

### Deliberately not in the snapshot: `breath`

The spec's `view` group listed `breath` beside `now` and `flick`. It is not
carried, and that is a decision rather than an oversight — recorded here
because this layer's whole contract is that absence is NAMED.

`u_breath` (`rust/src/nodes/game.rs`) is pushed to the hearing-pass material
alone, which the observer is not injected with, and it is a pure function of
`now` that scales the mood vignette. It moves no wave, no geometry, no
occlusion and no timing, so no bug this layer exists to diagnose can be caused
by it or hidden behind it. `flick` **is** carried by contrast, because it
gates reveal intensity and can drop to zero for a frame — a real "everything
went dark" bug. Carrying `breath` would mean injecting a third material into
the observer to report a number a reader can compute from `now`.

The spec's `level.oid per solid` is likewise not in the snapshot: it lives in
`explain_oids()`, whose `names` and `oids` arrays carry the whole census. It
is a table no frame changes, and a second copy per snapshot would only invite
the two to disagree.

**What is NOT absent, and must not be rebuilt.** The repository already
reads pixels back, and the next session should extend that rather than
start over:

| exists today | what it gives you |
|---|---|
| `game/tests/probe/occlusion_probe.gd` | `get_viewport().get_texture().get_image()`, `unproject_position` from world point to pixel, peak-brightness sampling with a small tolerance so a thin outline is not missed — grown into eleven gated checks with positive controls ([§8](#8-the-three-transports)) |
| `tools/probe_visibility.sh` | writes and removes `game/override.cfg` for a fixed windowed size (the *only* way to beat the fullscreen project setting), `UNSEEING_SEED=1` seeding (never `UNSEEING_DEMO` — its scheduled tap fires near the sample points), `caffeinate` on macOS, and the **warm-boot pair** law — two runs of each of its five scenes, both verdicts must agree |
| `test/web_probe.py` | a dependency-free PNG reader and pixel counter over a DevTools screenshot, plus the `?gprobe` G-channel stage that reads the data pass raw |

What Plan 2 adds on top of those is the **structure**: a reduction keyed by
the object-id table this layer's snapshot already reports, rather than a
human-chosen list of points to sample. That keying is why building the
digest second was the cheaper order rather than merely the safer one.

Plan 2's frozen design has since narrowed:
`docs/superpowers/specs/2026-08-11-pixel-oracle-gate-design.md` scopes it
to the oracle comparison only — `observe/oracle.rs` lit-or-dark verdicts
checked against real framebuffer samples inside the browser smoke gate —
and deliberately defers the digest. The original full-digest design
remains recorded in
`docs/superpowers/specs/2026-08-10-debug-observability-design.md`.

### The reproduction loop: what is left of it

The loop's own spec
(`docs/superpowers/specs/2026-08-11-reproduction-loop-design.md`) ran ahead
of the oracle gate and its **first two halves have landed**: the substrate
(seed decoupling, scripted input, the hero group, the determinism gate) and
then capture, restore and verification-by-re-capture —
[§10](#10-the-blob) through [§12](#12-the-two-reproduction-gates). The
snapshot is no longer one-way and a restore surface exists.

What remains is the third plan, and none of it is built:

- the **action tape** — a per-tick record of scripted input, and the
  primitives that compile down to it;
- **`tools/reproduce.sh`** — the driver that would replay a tape against a
  restored world;
- the full **diff verb** over blobs. `first_divergence` is its seed: it
  already names the first differing field of two states, and the missing
  piece is the surface and the whole-report shape rather than the law;
- **NDJSON traces** into `game/reports/`, with a decimation interval in the
  header.

See [Research — Agent-First Debugging](Research-Agent-First-Debugging) for
the survey behind both designs.

## 14. Known limits, collected

Everything on this page that will mislead you if you do not know it.

| limit | where | consequence |
|---|---|---|
| **`explain_ray` cannot see the shader** | [§1](#1-the-one-rule-and-the-one-thing-this-tool-cannot-do) | a semantic GLSL-only edit passes every PIPELINE gate. The browser smoke gate *does* execute the shaders under SwiftShader, but proves only that the canvas is not black and that the label lane carries more than one G level — a shader that fails to compile, a dead `CUSTOM0` binding, and nothing finer. The rendered probe suite ([§8](#8-the-three-transports)) is where such a break can show on real pixels, and it runs only on demand. The single most important line on this page. |
| **f32/f64 precision bound** | [Waves](Mechanics-Waves) | slot times derive from the f32 public lanes while `PulsePool::emit` decides on the f64 shadow. Deliberate — the lanes are what the shader reads. Harmless below ~3 h of continuous session. |
| **32 explanations remembered** | [§6](#6-the-physics-context-split) | a burst-firing client silently loses answers, and the refusal cannot say which of three causes fired. |
| **Retired cargo fixtures** | `rust/src/sight.rs`, `rust/src/observe/ray.rs`, `rust/src/level_plan.rs` | `retired_map_occluders()` / `retired_map_rects()` / `retired_map_walls()` are a **retired 20 × 20 / 10-wall map**. The shipped scene is 28 × 28 with 19 walls (`game/scenes/level_01.tscn`). They were renamed from `shipped_rects()` precisely because the old name produced a false chain-of-custody claim: the counts agree only by coincidence, because two walls are byte-identical between the maps and the other nine real walls fall outside every test segment's bounding box. **Anyone reasoning about occlusion from those fixtures is reasoning about a map that no longer exists.** The map-truth test is `test_explain_ray_matches_the_pinned_crossing_counts` in `game/tests/data_skins_test.gd`, which runs against the real scene. |
| **Paused-tree space queries** | [§2](#2-the-two-nodes) | `ProcessMode::ALWAYS` relies on Godot servicing space queries while paused. Verified on 4.7.1 headless; one test guards it. |
| **The hero's body is outside `explain_oids`** | [§3.3](#33-explain) | `HeroBody` hangs off the composition root, not the level, so the level's census cannot see it. It is the other occupant of the 0.7+ creature band, and no seam involving it is checkable from this layer. |
| **`slot_scan_limit` is not a count** | [§3.1](#31-snapshot) | it spans dead slots under live ones and pins at 64 for a whole slot lifetime on the wrapping pool. Read `live_slots` for a census. |
| **No digest** | [§13](#13-what-is-not-built) | three of four question classes are covered. "Does it look right" is not. |
| **A blob is a SAME-BUILD, SAME-PLATFORM artifact** | [§10.1](#101-the-format-and-the-hash) | the canonical bytes are exact for one build on one platform; the hash carries no promise across a format change (which is refused by version), across a different build, or across two machines whose float arithmetic produced different states in the first place. Blobs are debugging artifacts and reproduction inputs, never a save format. |
| **The physics/process interleave is a restore PRECONDITION** | [§9](#9-determinism---fixed-fps), [§12](#12-the-two-reproduction-gates) | a restored world lives the same future only where each process step is matched one-to-one with a physics tick, which `--fixed-fps 60` gives and a free-running frame rate does not. The gate's two legs count their frames from their own anchors for exactly this reason. |
| **The gate's window is 240 frames** | [§12](#12-the-two-reproduction-gates) | an omission whose effect takes longer than four seconds of simulated world to reach the snapshot is not surfaced by it. The window bounds what "no omission" means; it does not prove there is none. |
| **NaN sign and payload do not survive the wire** | [§10.2](#102-the-json-boundary-and-its-three-hazards) | every NaN is written `"NaN"` and read back as the canonical `f64::NAN`. The one NaN the state can hold is that exact pattern, and any future field carrying another would fail **loudly** at the round-trip test rather than quietly. |
| **gdUnit4 output cannot be trusted** | [Build, Test, Deploy §2](Engineering-Build-Test-Deploy) | the runner exits 0 on a suite that fails to *parse*, and prints a green `PASSED` on a Statistics line carrying failures. Read the exit code and the case count, nothing else. |

## 15. Testing this layer

The trap here is the **mirror assertion**: asserting
`snapshot()["slots"][3]["kind"]` against `pool.dat()[3].w` passes no matter
what either one does. Every observable test hand-derives its literals from
the contract instead. A kind-0 tap at the origin with `max_r 6.0`,
`speed 5.5`, born at `t = 0`, observed at `t = 0.5`, must report ring radius
**2.75** and remaining life **6.0/5.5 + 6.0 − 0.5**. Those numbers come from
[Waves §2](Mechanics-Waves), not from the code under test.

- **`cargo test`** — the pure modules under `rust/src/observe/` and
  `rust/src/reproduce/`, no Godot. The blob's own net is
  [§10.4](#104-the-two-pairs-of-twin-walks).
- **`game/tests/observer_test.gd`** — 37 cases driving the real node: the
  refusals (including the *wording* of the no-camera one), the freed-handle
  paths, the `unknown` array, the scan-bound-versus-census split, the echo
  book and its countdown, the shipped level's object ids — swept source boxes,
  creatures, and an id per censused box — the wall between spawn and fan and
  the pinning of wall names to their table, the sources' clockwork, the spawn,
  the composition root's injection, non-mutation, the pending/collect
  lifecycle, the total ray ledger, and the frozen world.
- **`game/tests/restore_test.gd`** — 18 cases on the READ side: capture's
  totality and its own hash, non-mutation, every capture-only refusal, the
  clock-versus-env check, the JSON round trip, the negative zero that
  survives it, the env group coming home in `capture_env`'s own shape, and
  the parser's refusals one damaged field at a time.
- **`game/tests/restore_transaction_test.gd`** — 8 cases on the WRITE side:
  the exact round trip through a world that moved on, the spurious-beat
  trap, both header refusals, the blob that lies about its own hash, the
  tampered field named at its dotted path, the out-trays that lose what the
  blob never held, and the tree that was already paused staying paused.
  Split from the suite above only because a gdUnit4 suite has a
  public-method ceiling and the read side had reached it.
- **`game/tests/data_skins_test.gd`** — the oracle contract, pinning
  `explain_ray` against crossing counts taken from the real scene. Watched
  failing for the right reason: widening the occluder shrink broke it before
  the change was reverted.

And the discipline that matters most, from the spec: **inject a known bug
and confirm the observable catches it.** An observable never shown to detect
a real fault has not been shown to work.

**That discipline is now the standing practice, with its evidence
recorded.** Every task of the capture/restore branch ended in a mutation
check — a constant flipped, a copy dropped, a step commented out — and the
observed failure was written into the commit body rather than asserted in
prose: `from_slots` skipping the `t0` copy, a transposed `max_r`/`speed` in
the out-tray replay (four cases naming `hero.queued_waves[0].max_r`), the
cat restore loop removed, and the true omission that only the gate could
see ([§12](#12-the-two-reproduction-gates)). A mutation nothing catches
marks the behaviour as unprotected, and the record is what lets the next
session tell the two apart.

## 16. Where to go next

- **[Waves](Mechanics-Waves)** — the pool contract every slot observation
  decodes, the eviction order, the occlusion `explain_ray` re-runs, and the
  precision bound.
- **[Level and Objects](Mechanics-Level-and-Objects)** — the object-id
  budget `explain_oids` checks against.
- **[Build, Test, Deploy](Engineering-Build-Test-Deploy)** — the gate this
  layer's suites and both probes run in, and the two ways its output lies.
- **[Research — the debug layer's first real battle](Research-Debug-Layer-Battle-Test)**
  — what this layer actually did across the issue #14 root cause and the
  superface rewrite: where it beat a frame outright, the four times someone
  reached for pixels anyway, and why a postcondition computed from the data
  structure the law wrote proves less than its name suggests.
- **[Overview](Mechanics-Overview)** — if you arrived here first, start
  there instead.
