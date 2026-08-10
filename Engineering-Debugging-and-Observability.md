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

*Current as of the state layer landing (2026-08-10). Constants quoted here
are the shipped values; the file named beside each one wins if they ever
disagree.*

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
> draws**. `explain_ray` calls `rust/src/sight.rs` and nothing else. **No
> gate in this repository executes GLSL** — not `cargo test`, not gdUnit4,
> not the browser smoke suite. A shader-only edit that leaves `sight.rs`
> untouched can make the picture badly wrong while every gate stays green.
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
> becomes infinite along Z. `cargo test` stays at 213 green, gdUnit4 stays
> at 158 green, `explain_ray` keeps answering correctly — and the screen is
> ruined. **If Rust and the screen disagree, this layer will side with
> Rust and tell you the shader is fine.**
>
> Closing this needs one of two things, neither of which exists yet: a
> **rendered probe** that compares `explain_ray`'s prediction against actual
> pixels for the same camera ray (extend the windowed-probe pattern in
> `game/tests/probe/occlusion_probe.gd`), or a **checksum pin** on the
> include's normalized source, so *any* edit — inserted, deleted or
> reordered — forces a deliberate re-pin instead of a silent pass. The
> rendered probe is the pixel layer, which is Plan 2.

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
| **Diff** | *no code, by design* — the caller samples two snapshots and compares | shipped as a method, not a function |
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
| `live_count` | the shaders' per-pixel loop bound |
| `slots` | 64 entries, always — one per pool slot |
| `next_eviction` | `{slot, rule, victim_kind}`: which slot the next emit would claim |
| `sources` | one entry per sound source (below) |
| `wall_rects` | `PackedVector4Array` of the occluder table |
| `wall_truncated` | `true` once the table has reached `MAXW = 32` (`rust/src/sight.rs`), because walls may then have been dropped |
| `camera` | `{position, forward}` — `forward` is the negated third basis column, since a Godot camera looks down its own −Z |
| `unknown` | the names of every field that could not be observed |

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

Each **source** carries `name`, `position`, `volume`, `reach`,
`walls_to_eye`, `source_floor`, `slot_pressure`. The split between the last
two is deliberate and worth understanding:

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
(`index`, `name`, `rect`, `crossed`, `contains_origin`). The name comes from
the level's own census, so a wall answers by the name it has in
`game/scenes/level_01.tscn`.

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
Returns `names`, `pairs` (`a`, `b`, `name_a`, `name_b`, `oid_a`, `oid_b`,
`delta`, `draws`), `violations` (indices into `pairs`), and `min_sep`
(`oid_palette::MIN_SEP` = 0.08). A pair with `draws == false` is two
touching objects that melt into one silhouette — the failure mode
[Level and Objects](Mechanics-Level-and-Objects) exists to prevent.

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
exist. Nothing in the repository reads a framebuffer back. If you are
looking for lit fraction, per-oid pixel counts, silhouette-versus-crease run
counts, or melted-pair detection *from actual pixels*, it is Plan 2 and
nobody has built it. See [§10](#10-what-is-not-built).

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
| `observer was never injected a camera — …` | snapshot only; the eye-free explainers keep working |
| `the injected camera has been freed` | as above |
| `the injected level carries no readable wave pool` | neither a `WaveCore` nor a shim with a `core()` accessor |
| `the observer stands in no physics world — …` | reflection only; the observer is outside a tree |
| `no such explanation request — never issued, already collected, or aged out` | see [§6](#6-the-physics-context-split) |
| `reflection request refused: speed / max_r / now / at-and-normal …` | a question whose numbers could only ever produce infinities |

Two of these are worth dwelling on.

**The camera is not optional equipment for a snapshot.** How many walls
stand between the hero and a source, and how muffled that source's standing
image is, are measured *from the eye*. Without one the observer would have to
invent an eye at the origin — and a plausible wrong number is the most
dangerous answer of all. This is the one rule, not an exception to it.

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

Today's two members:

| name in `unknown` | meaning |
|---|---|
| `flick` | the world skin's material could not answer `u_flick` — an unbound skin, or a level no frame has ever run over |
| `sources[N].source_floor` | source `N`'s limbs have never been pushed a `u_source_floor`, because no frame has driven `tick_sources` yet |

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

| key | meaning |
|---|---|
| `at` / `origin` / `normal` | where the sound is born, and where the rays actually start — `at` lifted by `clustering::RAY_ORIGIN_LIFT` off the surface |
| `reach` | how far each ray may travel, `min(max_r × 0.8, 6.0)` (`rust/src/clustering.rs`). **The commonest answer to "why did that wall stay silent" is that it stands past this.** |
| `fan_size` / `rays_cast` | the nominal fan (`ray_fan::RAYS` = 26) and what survived the hemisphere cull |
| `rays_missed` | reached full length, found nothing — silence with no wall behind it |
| `self_surface_drops` | vetoed as the sound's own birth surface |
| `merged_into_cells` | lost a 0.9 m cell (`clustering::CLUSTER_CELL`) to a nearer hit |
| `dropped_past_budget` | ranked past `budget` and never scheduled |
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

**As of this writing the godot-mcp driver is not part of the repository.**
Nothing installs it, pins it, ignores it, or checks that it stays out of a
shipped artifact. It works today only because `WaveObserver` is an ordinary
node any GDScript one-liner can call, which is also why the transport story
holds without it: the same calls run from a test, from the remote debugger,
or from a scratch script. Two things must be true before it lands —
`game/addons/godot_mcp/` must be **gitignored** (`deploy.sh` ships the tree
by `git archive`, so a committed dev addon rides to the droplet and into the
wasm export, and `ci/vendor-gdunit4.sh` governs `game/addons/` on the
assumption that gdUnit4 is its only tenant), and `test/repo_hygiene.sh` must
enforce that from both directions — nothing tracked under the path, and the
ignore rule itself still present.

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

This matters nowhere in the shipped gate today, because nothing in the state
layer writes a trace file — a gdUnit4 suite drives the clock by hand and
compares within one run. It becomes load-bearing the moment the dump scene
exists. The warm-boot law from [Build, Test, Deploy §8](Engineering-Build-Test-Deploy)
applies to those runs unchanged: two runs, and only an agreeing pair counts.

## 10. What is NOT built

Plan 1 shipped the state layer. **Plan 2 — the pixel layer — does not
exist.** No file, no stub, no partial implementation. Specifically absent:

- `rust/src/observe/digest.rs` and `digest::reduce(...)`
- any viewport readback (`get_texture().get_image()`) anywhere in the repo
- the windowed dump scene and its NDJSON capture into `game/reports/`
- the rendered probe that would close the shader gap in
  [§1](#1-the-one-rule-and-the-one-thing-this-tool-cannot-do)
- lit fraction, per-oid pixel counts, silhouette-versus-crease run counts,
  and melted-pair detection **from pixels** (`explain_oids` detects melted
  pairs from *geometry and ids*, which is a different and weaker claim)

The design for all of it is frozen in
`docs/superpowers/specs/2026-08-10-debug-observability-design.md`. The
digest is keyed by the object-id table this layer's snapshot already
reports, which is why building it second was the cheaper order rather than
merely the safer one.

## 11. Known limits, collected

Everything on this page that will mislead you if you do not know it.

| limit | where | consequence |
|---|---|---|
| **`explain_ray` cannot see the shader** | [§1](#1-the-one-rule-and-the-one-thing-this-tool-cannot-do) | a GLSL-only edit passes every gate. The single most important line on this page. |
| **f32/f64 precision bound** | [Waves](Mechanics-Waves) | slot times derive from the f32 public lanes while `PulsePool::emit` decides on the f64 shadow. Deliberate — the lanes are what the shader reads. Harmless below ~3 h of continuous session. |
| **32 explanations remembered** | [§6](#6-the-physics-context-split) | a burst-firing client silently loses answers, and the refusal cannot say which of three causes fired. |
| **Retired cargo fixtures** | `rust/src/sight.rs`, `rust/src/observe/ray.rs`, `rust/src/level_plan.rs` | `retired_map_rects()` / `retired_map_walls()` are a **retired 20 × 20 / 10-wall map**. The shipped scene is 28 × 28 with 19 walls (`game/scenes/level_01.tscn`). They were renamed from `shipped_rects()` precisely because the old name produced a false chain-of-custody claim: the counts agree only by coincidence, because two walls are byte-identical between the maps and the other nine real walls fall outside every test segment's bounding box. **Anyone reasoning about occlusion from those fixtures is reasoning about a map that no longer exists.** The map-truth test is `test_explain_ray_matches_the_pinned_crossing_counts` in `game/tests/data_skins_test.gd`, which runs against the real scene. |
| **Paused-tree space queries** | [§2](#2-the-one-node) | `ProcessMode::ALWAYS` relies on Godot servicing space queries while paused. Verified on 4.7.1 headless; one test guards it. |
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
- **`game/tests/observer_test.gd`** — 20 cases driving the real node: the
  refusals, the freed-handle paths, the `unknown` array, the shipped level's
  object ids, the wall between spawn and fan, the composition root's
  injection, non-mutation, the pending/collect lifecycle, the total ray
  ledger, and the frozen world.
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
