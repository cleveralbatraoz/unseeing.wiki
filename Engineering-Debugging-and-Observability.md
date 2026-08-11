# Engineering — Debugging and Observability

Debugging this game used to mean taking a picture of it. A picture is the
worst observable there is: slow to produce, expensive to read, and mute
about causes. It can show that a seam did not draw. It cannot say that two
solids were handed the same object id.

This page describes the layer that replaced the picture for three of the
four question classes — *is this visible*, *what happened over time*, and
*where is everything*. The fourth, *does it look right*, still needs
pixels and is **not built**; see [§10](#10-what-is-not-built).

Sources of truth: `rust/src/nodes/observer.rs` (the one registered class),
`rust/src/observe/{mod,pool,evict,ray,oids,reflect}.rs` (all the law),
`game/scripts/main.gd` (injection), `game/tests/observer_test.gd` and
`game/tests/data_skins_test.gd` (the pins).

*Current as of the reproduction substrate landing (2026-08-11): the hero
group, the scripted input entry points, and the determinism gate. Constants
quoted here are the shipped values; the file named beside each one wins if
they ever disagree.*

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
> draws**. `explain_ray` re-runs `rust/src/sight.rs` (plus the two
> transmission constants it reads from `rust/src/level_plan.rs`) and touches
> no GLSL at all.
>
> **No gate in this repository asserts that the shaders are CORRECT.**
> `cargo test` and gdUnit4 never execute GLSL. The browser smoke gate
> (`test/web_smoke.sh`, run from `ci/pipeline.sh`) *does* — it loads the real
> wasm export in headless Chrome under SwiftShader
> (`--enable-unsafe-swiftshader`), so every shader in the game genuinely
> compiles and runs there. But all it then asserts is that the loader overlay
> went away and that **at least 40 pixels** are brighter than 24
> (`test/web_probe.py` fails on `lit < 40`, so exactly 40 passes). That catches a shader which fails to compile, or a
> canvas that stays black. It catches nothing finer. A shader-only edit that
> leaves `sight.rs` untouched can make the picture badly wrong while every
> gate stays green.
>
> The sibling pin `test_pool_slab_test_mirrors_the_rust_reference`
> (`game/tests/data_skins_test.gd`) compares the shader **as text**, via
> eight `String.contains` assertions. A substring pin is structurally blind
> to *inserted* code, and it names none of these constructs in
> `game/shaders/pulse_pool.gdshaderinc`:
>
> - the `for (int k = 0; k < 3; k++)` slab-loop bound
> - the `t0 > t1` early return
> - the `lo`/`hi` rect packing from `rect.xy` / `rect.zw`
> - the **Z half** of `wall_near` (only the X half is pinned)
> - the axis-parallel branch body (the `abs(d[k]) < 1e-6` case)
> - the `i >= u_wall_count` loop breaks
>
> Concretely: narrow that slab loop to `k < 2` and every wall in the game
> becomes infinite along Z. `cargo test` stays green, gdUnit4 stays green,
> the smoke gate still finds a lit canvas, `explain_ray` keeps
> answering correctly — and the screen is ruined. **If Rust and the screen
> disagree, this layer will side with Rust and tell you the shader is fine.**
>
> Closing this needs one of two things, neither of which exists yet: a
> **rendered probe** that compares `explain_ray`'s prediction against actual
> pixels for the same camera ray, or a **checksum pin** on the include's
> normalized source, so *any* edit — inserted, deleted or reordered — forces
> a deliberate re-pin instead of a silent pass.
>
> Note what is *already* there for the first option:
> `game/tests/probe/occlusion_probe.gd` reads the framebuffer back
> (`get_viewport().get_texture().get_image()`), projects world points to
> pixels with `unproject_position`, and samples brightness; and
> `tools/probe_visibility.sh` boots it windowed at a fixed size through
> `game/override.cfg` as a warm-boot pair whose two verdicts must agree.
> **The harness exists — the comparison against `explain_ray` does not.**
> Extend that probe; do not rebuild it. The full structured version is the
> pixel layer, which is Plan 2 ([§10](#10-what-is-not-built)).

Everything else on this page is trustworthy in the way the tests below pin
it. This one is not, and no passing gate will tell you so.

## 2. The one node

`WaveObserver` (`rust/src/nodes/observer.rs`) is a plain `Node`, registered
like every other Rust class. It owns nothing, drives nothing, and adds no
law: it holds handles to the systems it was **injected** with, calls the
pure functions in `rust/src/observe/`, and converts the results to
`VarDictionary` so `JSON.stringify` can encode them.

The composition root builds it exactly as it builds `HeroBody` and
`WaveLevel` (`game/scripts/main.gd`):

```gdscript
observer = WaveObserver.new()
observer.inject(level, player.camera)
add_child(observer)
```

Two handles, both optional and both checked on every call. The wave pool is
deliberately *not* injected separately — the level already has it, and two
references to one pool could disagree. The observer reaches it through
`WaveLevel::pulse_handle()`, accepting either a `WaveCore` directly (as a
suite hands one over) or the GDScript `Pulses` shim, via its public
`core()` accessor (`game/scripts/pulses.gd`).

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

## 3. The four verbs

| verb | entry point | status |
|---|---|---|
| **Snapshot** | `snapshot(now) -> Dictionary` | shipped |
| **Diff** | *none* — the caller samples two snapshots and compares them | **no code, by design** |
| **Explain** | `explain_ray`, `explain_oids`, `explain_eviction`, `request_explain_reflection` + `take_explanation` | shipped |
| **Digest** | `observe::digest::reduce(...)` | **NOT BUILT** — Plan 2 |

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
| `hero` | `{position, velocity, yaw, pitch, last_tap, tap_target, tap_queued, queued_waves}` — the hero bound at the same instant as the pool: body transform and velocity, the eye's pitch, the cane's clocks, the queued-intent flag, and the wave out-tray (each entry keyed `type`/`at`/`max_r`/`speed`/`gain`/`echoes`/`normal`, the same vocabulary as the player's own `queued_waves()`). Injected separately via `inject_hero(player)` (`game/scripts/main.gd`); **absence is named, not refused** — no player, a freed player, or a camera-less player all omit the key and push `"hero"` into `unknown`, deliberately unlike the camera (see [§4](#4-the-refusal-contract)): the hero is additive equipment, the eye is not |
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
`next_emit`, `walls_to_eye`, `source_floor`, `slot_pressure`. `cadence` is the
interval the gate books by, read live off the designer's knob; `next_emit` is
the appointment it is holding, on the same simulated clock. A gate that
**cannot** fire — a non-positive or non-finite interval, or a source that
never built — reports no `next_emit` at all rather than the stale date it is
sitting on (see [§5](#5-the-unknown-grammar)). Between them they answer "the
fan has gone quiet", which otherwise could only be answered by waiting to see
whether it stayed quiet.

The split between `walls_to_eye` and `source_floor` is deliberate and worth
understanding:

- `walls_to_eye` is a **question**, asked here against the same `sight`
  oracle the shaders transliterate.
- `source_floor` is **state**, read straight back off the source's limb
  (`get_instance_shader_parameter`), because `WaveLevel::tick_sources`
  composed it and pushed it. Recomputing `volume × muffle` at the boundary
  would put the same rule in two places, and the two would agree right up
  until the frame they mattered — a frozen world, a stalled `_process`, a
  term added to one of them — while the observer went on confidently
  reporting a number no shader was holding.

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
do to one sight line. Returns `from`, `to`, `wall_top` (`level_plan::WALL_H`
= 3.0), `camera_crossings`, `source_crossings`, `hum_transmission`,
`source_transmission`, and a `walls` array of per-wall verdicts
(`index`, `name`, `rect`, `crossed`, `contains_origin`). A wall answers by
the name it has in `game/scenes/level_01.tscn`.

The names are read off the wall handles the level kept **when it derived the
table**, not off a fresh walk of the scene. `names[i]` claims to name
`wall_rects[i]`, and the table is derived once, at `_ready` — so a walk that
found the tree rearranged since would slide every name one slot off its rect
and blame an innocent wall. (It also cost an O(scene nodes) walk with a
dynamic-cast probe per node, per sight line.) The handles are live: a renamed
wall reports its new name, and a wall freed since derivation keeps its slot
under a `<freed wall N>` placeholder rather than shifting everyone after it.

The two crossing counts differ **only** on the birth wall — the camera
occluder counts every wall, the source occluder skips the one that contains
the origin. That asymmetry is the reason a tap struck flush on a wall still
lights that wall's near face; it is documented on
[Waves §4](Mechanics-Waves). The transmissions are `HUM_THROUGH^n` and
`SOURCE_THROUGH^n` for the *respective* counts — `hum_transmission` is keyed
to `source_crossings`, not to the camera's.

**Read [§1](#1-the-one-rule-and-the-one-thing-this-tool-cannot-do) before
using this for a shader bug.**

**`explain_oids() -> Dictionary`** — the touch graph over every painted box
in the level, and whether the flat object ids actually draw the seams.
Returns `names` and `oids` (parallel and complete — every censused box
reports its id whether it touches anything or not), `pairs` (`a`, `b`,
`name_a`, `name_b`, `oid_a`, `oid_b`, `delta`, `draws`), `violations`
(indices into `pairs`), and `min_sep` (`oid_palette::MIN_SEP` = 0.08). A pair
with `draws == false` is two touching objects that melt into one silhouette —
the failure mode [Level and Objects](Mechanics-Level-and-Objects) exists to
prevent.

**The census measures what `WaveLevel::assign_oids` measured**, which is the
only way the check can be as strong as the law it explains
(`rust/src/nodes/level.rs`):

- the painted solids, and the two slabs everything stands on;
- each sound source under its **swept** box — grown by `sweep_margin`,
  exactly as the colouring grows it, so a crate the fan's guard ring reaches
  on half of every cycle is a pair rather than a clean bill of health. One
  entry per id a source paints its limbs with, all sharing that box;
- the level's **creatures**: `WaveCat` carries a hardcoded id in the 0.7+
  band precisely so it cannot melt into the wall it walks past, and its id is
  read back off the limb the shader draws from.

**`HeroBody` is not in the census and cannot be**: it is a child of the
composition root, not of the level, so the level's own walk never sees it.
The other occupant of the creature band is therefore outside this report.

This is the observable that answers "why did that seam disappear" without a
single pixel, and `test_the_shipped_level_has_no_object_id_violations`
holds the shipped map to it in the gate.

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
comparison alone (see [§10](#10-what-is-not-built)).

What does exist, and is not part of this layer, is a **hand-rolled pixel
probe**: `game/tests/probe/occlusion_probe.gd` reads a viewport back and
samples a handful of projected points, driven windowed by
`tools/probe_visibility.sh`. That is a spot check with a human-chosen point
list, not a structured reduction — but it is the machinery Plan 2 should
grow from. See [§10](#10-what-is-not-built).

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

Two of these are worth dwelling on.

**The camera is not optional equipment for a snapshot.** How many walls
stand between the hero and a source, and where the eye itself stands and
looks, are measured *from the eye*. Without one the observer would have to
invent an eye at the origin — and a plausible wrong number is the most
dangerous answer of all. This is the one rule, not an exception to it.

`source_floor` is **not** one of those quantities, and the reason string does
not claim it is: the standing image is read straight back off the source's own
limbs and would be reportable with no camera in the scene at all. It is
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
`source_floor` of 0.0 is a source muffled to silence. Reporting either as
zero when it was in fact never pushed would be exactly the vacuous pass the
layer exists to prevent.

Today's four members:

| name in `unknown` | meaning |
|---|---|
| `flick` | the world skin's material could not answer `u_flick` — an unbound skin, or a level no frame has ever run over |
| `sources[N].source_floor` | source `N`'s limbs have never been pushed a `u_source_floor`, because no frame has driven `tick_sources` yet |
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

### The live loop

The cycle is fixed, and freeze-then-step is what makes it trustworthy —
without it the state moves between the tap and the snapshot:

```
freeze          the clock stops; observation cannot race logic
input           tap / walk — the hero makes a sound
step N frames   advance exactly, deterministically
snapshot(now)   the state vector, as JSON
explain_*(…)    why, when the snapshot is not enough
screenshot      LAST RESORT ONLY
```

**The godot-mcp addon itself is untracked by design, and the guards that
keep it out of a shipped artifact are in place** (commit `750d161`):
`.gitignore` carries the `game/addons/godot_mcp/` rule (`deploy.sh` ships
the tree by `git archive`, so a committed dev addon would ride to the
droplet and into the wasm export, and `ci/vendor-gdunit4.sh` governs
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

`game/scripts/main.gd` accumulates `now += dt` from **real frame deltas**.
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
pool; `UNSEEING_DEMO`/`?demo` still seed too (`game/scripts/main.gd`,
`_seed_armed()`).

> ### ⚠ `JSON.stringify`'s full precision does not reach vectors
>
> The trap this gate had to dodge, worth knowing anywhere state is
> serialized: `JSON.stringify(d, "", true, true)` prints a **bare float**
> at full precision, but a `Vector3`/`Vector4` (and every packed vector
> array) serializes through its pretty-print — `"(1.0, 2.0, 3.0)"` — so a
> one-ULP drift in a vector component is invisible to the string while the
> same drift in a bare float changes it. The probe therefore decomposes
> every vector into bare-float arrays (`canonicalize()`) before
> stringifying. Plan 2's capture blob must use the same discipline (its
> spec's canonical-bytes hash already does).

The warm-boot law from [Build, Test, Deploy §8](Engineering-Build-Test-Deploy)
applies unchanged: two runs, and only an agreeing pair counts. NDJSON trace
files remain Plan 3 territory; a gdUnit4 suite still drives the clock by
hand and compares within one run.

## 10. What is NOT built

Plan 1 shipped the state layer. **Plan 2 — the pixel layer — does not
exist.** No file, no stub, no partial implementation. Specifically absent:

- `rust/src/observe/digest.rs` and `digest::reduce(...)` — the **structured
  reduction** of a pixel buffer to facts
- the windowed **dump scene** and its NDJSON capture into `game/reports/`,
  with a decimation interval in the header
- the **comparison** that would close the shader gap in
  [§1](#1-the-one-rule-and-the-one-thing-this-tool-cannot-do): a probe
  asserting rendered pixels against `explain_ray`'s prediction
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

`u_breath` (`game/scripts/main.gd`) is pushed to the hearing-pass material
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
| `game/tests/probe/occlusion_probe.gd` | `get_viewport().get_texture().get_image()`, `unproject_position` from world point to pixel, peak-brightness sampling with a small tolerance so a thin outline is not missed |
| `tools/probe_visibility.sh` | writes and removes `game/override.cfg` for a fixed windowed size (the *only* way to beat the fullscreen project setting), `UNSEEING_DEMO=1` seeding, `caffeinate` on macOS, and the **warm-boot pair** law — two runs, both verdicts must agree |
| `test/web_probe.py` | a dependency-free PNG reader and pixel counter over a DevTools screenshot |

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

A third program is specced and sequenced **ahead** of the oracle gate: the
**reproduction loop**
(`docs/superpowers/specs/2026-08-11-reproduction-loop-design.md`) —
`capture()` as a restorable blob wider than `snapshot()`, a `WaveRestorer`
node that injects it back into a fresh boot as one refuse-or-succeed
transaction, a per-tick action tape with primitives compiled down to it,
and verification by re-simulation. Until it lands, the snapshot remains
strictly one-way and no restore surface exists. See
[Research — Agent-First Debugging](Research-Agent-First-Debugging) for the
survey behind both designs.

## 11. Known limits, collected

Everything on this page that will mislead you if you do not know it.

| limit | where | consequence |
|---|---|---|
| **`explain_ray` cannot see the shader** | [§1](#1-the-one-rule-and-the-one-thing-this-tool-cannot-do) | a semantic GLSL-only edit passes every gate. The browser smoke gate *does* execute the shaders under SwiftShader, but only proves the canvas is not black — it catches a shader that fails to compile and nothing finer. The single most important line on this page. |
| **f32/f64 precision bound** | [Waves](Mechanics-Waves) | slot times derive from the f32 public lanes while `PulsePool::emit` decides on the f64 shadow. Deliberate — the lanes are what the shader reads. Harmless below ~3 h of continuous session. |
| **32 explanations remembered** | [§6](#6-the-physics-context-split) | a burst-firing client silently loses answers, and the refusal cannot say which of three causes fired. |
| **Retired cargo fixtures** | `rust/src/sight.rs`, `rust/src/observe/ray.rs`, `rust/src/level_plan.rs` | `retired_map_rects()` / `retired_map_walls()` are a **retired 20 × 20 / 10-wall map**. The shipped scene is 28 × 28 with 19 walls (`game/scenes/level_01.tscn`). They were renamed from `shipped_rects()` precisely because the old name produced a false chain-of-custody claim: the counts agree only by coincidence, because two walls are byte-identical between the maps and the other nine real walls fall outside every test segment's bounding box. **Anyone reasoning about occlusion from those fixtures is reasoning about a map that no longer exists.** The map-truth test is `test_explain_ray_matches_the_pinned_crossing_counts` in `game/tests/data_skins_test.gd`, which runs against the real scene. |
| **Paused-tree space queries** | [§2](#2-the-one-node) | `ProcessMode::ALWAYS` relies on Godot servicing space queries while paused. Verified on 4.7.1 headless; one test guards it. |
| **The hero's body is outside `explain_oids`** | [§3.3](#33-explain) | `HeroBody` hangs off the composition root, not the level, so the level's census cannot see it. It is the other occupant of the 0.7+ creature band, and no seam involving it is checkable from this layer. |
| **`slot_scan_limit` is not a count** | [§3.1](#31-snapshot) | it spans dead slots under live ones and pins at 64 for a whole slot lifetime on the wrapping pool. Read `live_slots` for a census. |
| **No digest** | [§10](#10-what-is-not-built) | three of four question classes are covered. "Does it look right" is not. |
| **gdUnit4 output cannot be trusted** | [Build, Test, Deploy §2](Engineering-Build-Test-Deploy) | the runner exits 0 on a suite that fails to *parse*, and prints a green `PASSED` on a Statistics line carrying failures. Read the exit code and the case count, nothing else. |

## 12. Testing this layer

The trap here is the **mirror assertion**: asserting
`snapshot()["slots"][3]["kind"]` against `pool.dat()[3].w` passes no matter
what either one does. Every observable test hand-derives its literals from
the contract instead. A kind-0 tap at the origin with `max_r 6.0`,
`speed 5.5`, born at `t = 0`, observed at `t = 0.5`, must report ring radius
**2.75** and remaining life **6.0/5.5 + 6.0 − 0.5**. Those numbers come from
[Waves §2](Mechanics-Waves), not from the code under test.

- **`cargo test`** — the pure modules under `rust/src/observe/`, no Godot.
- **`game/tests/observer_test.gd`** — 29 cases driving the real node: the
  refusals (including the *wording* of the no-camera one), the freed-handle
  paths, the `unknown` array, the scan-bound-versus-census split, the echo
  book and its countdown, the shipped level's object ids — swept source boxes,
  creatures, and an id per censused box — the wall between spawn and fan and
  the pinning of wall names to their table, the sources' clockwork, the spawn,
  the composition root's injection, non-mutation, the pending/collect
  lifecycle, the total ray ledger, and the frozen world.
- **`game/tests/data_skins_test.gd`** — the oracle contract, pinning
  `explain_ray` against crossing counts taken from the real scene. Watched
  failing for the right reason: widening the occluder shrink broke it before
  the change was reverted.

And the discipline that matters most, from the spec: **inject a known bug
and confirm the observable catches it.** An observable never shown to detect
a real fault has not been shown to work.

## 13. Where to go next

- **[Waves](Mechanics-Waves)** — the pool contract every slot observation
  decodes, the eviction order, the occlusion `explain_ray` re-runs, and the
  precision bound.
- **[Level and Objects](Mechanics-Level-and-Objects)** — the object-id
  budget `explain_oids` checks against.
- **[Build, Test, Deploy](Engineering-Build-Test-Deploy)** — the gate this
  layer's suites run in, and the two ways its output lies.
- **[Overview](Mechanics-Overview)** — if you arrived here first, start
  there instead.
