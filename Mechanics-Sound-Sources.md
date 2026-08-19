# Mechanics — Sound Sources

A **sound source** is a thing in the world that makes noise the hero did not
make: the fan, the radio, whatever comes next. Unlike the hero's own taps,
echoes and footsteps, a source is *always felt* by its standing SILHOUETTE —
even through a wall, dimmed but never erased (`SOURCE_THROUGH`, §6 below) —
which is what makes them the hero's landmarks: you can find a room's shape
before you can hear what is happening in it. Its WAVE, though, obeys the
same wall law as every other sound in the game
([Waves §4](Mechanics-Waves)): full reveal with a clear line from source to
lit point, nothing at all once a wall stands between them — and the same
for the travelling shell, so neither the surfaces it would light nor the
ring itself reaches past a wall. A source in another room is therefore
**visible but silent** — you hear it only once you share its room or stand
at a doorway that still gives it a clear line to you.

Sources of truth: `rust/src/sound_source.rs` (the laws, pure),
`rust/src/nodes/source.rs` (the abstraction, engine boundary),
`rust/src/fan_wave.rs` + `rust/src/nodes/fan.rs`,
`rust/src/radio_wave.rs` + `rust/src/nodes/radio.rs`,
`rust/src/nodes/level.rs::tick_sources`,
`rust/src/render/reveal.rs` (`source_image`, `PRESENCE`),
`rust/src/render/detail.rs` (the detail knee, §7),
`game/shaders/data_xray.gdshader`.

---

## 1. Why a trait and not a base class

**gdext cannot derive one registered Godot class from another.** So "a radio
IS a sound source" cannot be inheritance. It is a plain Rust trait published
to the engine with `#[godot_dyn]`:

```rust
#[godot_dyn]
impl SoundSource for SoundRadio { … }
```

That registers a `Class → dyn SoundSource` upcast in a global registry.
`Gd::try_dynify::<dyn SoundSource>()` then turns *any* child node whose
**dynamic** class implements it into a `DynGd<Node, dyn SoundSource>`. The
level walks its subtree once and collects every source without naming a
single concrete class:

```rust
if let Ok(solid) = child.clone().try_dynify::<dyn WaveSolid>() { … }
else if let Ok(source) = child.clone().try_dynify::<dyn SoundSource>() { … }
```

The same mechanism carries `WaveSolid` for the four solid shapes. **Adding a
third source class or a fifth shape requires no edit to `level.rs`.**

Caveat worth knowing: `try_dynify` matches the *dynamic* class only — it
will not find an `AsDyn` impl on a superclass. And `#[godot_dyn]` must be
used in the same crate as the class, since `AsDyn` is a foreign trait.

## 2. The trait

```rust
pub trait SoundSource {
    fn hub(&self) -> Vector3;                 // where waves are born, right now
    fn voice(&self) -> Voice;                 // volume, cadence, speed, spread
    fn role_count(&self) -> u8;               // how many semantic limb roles it paints
    fn set_role_labels(&mut self, labels: &[f64]);   // bake the level's choices
    fn role_label(&self, role: usize) -> Option<f64>; // read back from a built limb
    fn inject(&mut self, pulses: Gd<RefCounted>, skin: Gd<Material>);
    fn advance(&mut self, t: f64);            // clockwork + emit whatever falls due
    fn set_image(&mut self, image: SourceImage);  // volume AND muffle, apart
    fn sweep_margin(&self) -> f64 { 0.0 }     // how far moving parts swing
                                              // past the sampled pose
    fn next_emit(&self) -> Option<f64> { None }   // the appointment, readable
    fn restore_appointment(&mut self, next: f64); // the restore door
}
```

The role methods replaced the old flat `oids()` list. A source declares how
many semantic limb roles it paints; those roles enter the level's separation
graph as distinct classes **per placed instance**, the level graph-colours a
numeric label for each and bakes it back through `set_role_labels`, and
`role_label` answers from an actual built limb's `CUSTOM0` — never a
mirrored copy of what the allocator intended to write. `next_emit` exists
for the debug observer ("has the fan gone quiet?" without waiting to see);
`restore_appointment` is capture/restore's door, called *after* the clock
lands so the jumped-clock law (§5) never buys a spurious beat on a restore.

`SourceRig` (same file) holds the two organs every source has: the cadence
gate and the list of mesh limbs, each remembered with its role index (so the
standing image and the level's label assignment can reach all of them). It
deliberately does **not** own `pulses`/`data_mat` — those stay visible in
each node's own `#[var]` fields where a designer and a test can see them.

## 3. THE VOLUME LAW

> **Volume is amplitude.** A spherical wave's pressure falls as `p(r) = A/r`
> and stays audible while `p(r) > p_min`, so the distance it carries is
> `r_max = A / p_min` — **linear in amplitude**.

Therefore, from one knob in `(0, 1]`:

| derived | formula | fan (0.75) | radio (1.0) |
|---|---|---|---|
| reach | `FULL_REACH × volume`, `FULL_REACH = 12 m` | 9.0 m | 12.0 m |
| pool gain | `volume` | 0.75 | 1.00 |
| standing acoustic image | `volume` | 0.75 | 1.00 |

The fan's numbers are exactly what it shipped with before volume existed —
the law was chosen so the validated world did not move.

**What the ladder is NOT.** It is a factor of 1.33, while one wall
(`SOURCE_THROUGH = 0.3`) is a factor of 3.33. So a source's standing image
is a **composite of loudness and geometry**, never loudness alone: the quiet
fan beside you reads 0.75 while the loud radio one wall east reads 0.30, and
that is correct — a quiet thing in the room genuinely does sound louder than
a loud thing next door. The ladder shows itself at *equal wall count*, and
that is where it is pinned (`radio_wave.rs`). What actually tells two
sources apart in play is the whole voice: reach (whether you feel it here at
all), cadence, spread, and the gain every wave paints on what it washes.

**Why one knob and not three:** a designer cannot author a "loud" source
that dies after three metres. Reach is not independently settable, so the
knobs cannot contradict each other.

`Volume::new` is total: NaN → silent, out-of-range → clamped. A gain outside
`[0, 1]` would bleed into the pool's packed kind digits, so the clamp is
correctness, not politeness.

## 4. Spread — the other axis

```rust
pub enum Spread {
    Even,                        // a radio fills its room; turning it changes nothing
    Cone { cos_half: f64 },      // a directed wash, aimed at the instant of birth
}
```

`Spread::beam(aim)` maps onto the pool's two lanes: `Even` throws the aim
away and emits the ZERO beam vector (the pool's omnidirectional sentinel,
`OMNI_COS = -2`), `Cone` carries the aim with its width.

This is not cosmetic. In `data_core.gdshaderinc` the **cone gate comes
first**, before the per-fragment wall loop: a fragment outside a directed
wash's cone reveals nothing, so a swept source skips the expensive occlusion
work for most of the screen. An even source pays the full loop wherever its
radius reaches.

## 5. Cadence

`Cadence::every(interval)` is the gate every source's clock runs through
(and the cat's idle presence too). Laws:

- the first wave waits one full interval — a source does not sound at `t=0`;
- a beat rebooks from **`t`**, not from the missed appointment, so a stalled
  or jumped clock buys a single wave and never a backfilled burst;
- a non-positive or non-finite interval **never fires** — a misconfigured
  source is silent, not a wave every frame;
- the interval is **live**: `SourceRig::beat` re-reads the voice and calls
  `Cadence::retune` on every beat, so a cadence knob is as live as volume
  and cone width. The appointment already booked stands and the new interval
  governs every one after it, so a knob moved mid-flight never makes a
  source jump, double-fire, or fall silent for longer than one old interval;
- the appointment is **readable and restorable**: `Cadence::next_at` answers
  `None` when no appointment is being kept (a silenced or poisoned gate)
  rather than a plausible stale date, and `Cadence::restore` rebuilds a gate
  with the interval AND the captured appointment exactly — an overdue one
  stays overdue and fires on the very next beat.

## 6. The standing acoustic image

A source is *always felt*, wave or no wave. It wears
`data_xray.gdshader`, whose fragments write their depth inside the
always-on-top BAND — `ALWAYS_ON_TOP - SOURCE_BAND * (dist /
DIST_PACK_RANGE)`, with `SOURCE_BAND = 1.0e-3` and its inverse witness
`depth_is_acoustic_image` owned by `rust/src/render/depth.rs` (see
[Rendering](Mechanics-Rendering)) — so the hardware depth test can never
hide them behind the world, while two sources still resolve against each
other by true distance. Its reveal is

```glsl
float reveal = source_image(reveal_at(v_world), u_source_volume, u_source_muffle);
// source_image(wave, volume, muffle) = clamp(muffle * max(wave, volume), 0, 1)
```

**The order is the law**, and it was wrong until 2026-08-18. The level used
to pre-multiply the two into a single `u_source_floor`:

```
image = voice.volume.image() × SOURCE_THROUGH ^ (walls between eye and hub)
```

which reached the skin as a FLOOR under `max(reveal_at(...), image)` — and a
floor only ever competes. A source's hub is unwalled from its own body by
construction, so `reveal_at` reads near full strength there however many
walls stand between that source and the player: the `max` handed back the
full strength and `SOURCE_THROUGH` was discarded. The documented
0.30 / 0.09 / 0.027 ladder held only while the source happened to be silent,
which for a running fan or radio is never.

The two numbers are delivered apart now — `u_source_volume` and
`u_source_muffle`, both instance uniforms, both computed once per frame per
source by `WaveLevel::tick_sources` — and composed so the muffle multiplies
the **whole** acoustic image, the standing silhouette and any wave washing
the body alike. `rust/src/render/reveal.rs::source_image` is the pure law
both sides answer to. With no wall between, `muffle` is 1.0 and the result
is exactly the old `max`, so a source in the room you are standing in reads
bit-for-bit as it always did.

The muffle itself is `level_plan::source_muffle(walls, props)` =
`SOURCE_THROUGH^walls × prop_through()^props`, where `prop_through()` is
`√SOURCE_THROUGH` ≈ 0.548 (`rust/src/level_plan.rs`) — **two props cost
exactly one wall**, derived rather than chosen beside it, and a stated
stylisation, not a diffraction coefficient: this engine has no frequency
axis to compute one from. Props do not stop waves; they only take from a
silhouette's clarity. So `WaveLevel::source_muffle` walks two tables on
purpose — the wall table the shaders also read, and a prop-only table that
never enters a uniform. This occluder also counts **every** wall on the
eye–hub line, including the one the source stands inside — the opposite
choice from the wave law, which skips the birth wall (§10).

Both halves of "per instance" are load-bearing:

- **per object, not per fragment** — a per-fragment sight test would tear a
  source's silhouette bright/dim along a wall's screen edge; the source must
  dim as a coherent whole;
- **per instance, not per material** — every source in the world shares one
  acoustic-image material, so a material uniform would make the quiet fan
  and the loud radio brighten and dim as a single object.

(The reveal from waves actually in flight is still per-fragment
wall-occluded in `reveal_at`, shared through the data core.)

**The PRESENCE floor.** "A source is always visible" was not arithmetically
true until it was made so: the muffle ladder puts a three-wall source at
0.027, the breathing vignette keeps 0.45 of a pixel at the screen edge, and
the film grain swings 0.017 either way — so the third rung sat *below the
noise it was drawn in*, in every shipped frame. The skin now ends with
`ALBEDO.r = max(ALBEDO.r, u_presence)`, where the floor is
`PRESENCE = 2 × GRAIN_AMP` = 0.068 (`rust/src/render/reveal.rs::PRESENCE`;
`GRAIN_AMP = 0.034` lives in `rust/src/render/grain.rs`) — chosen against
the noise it has to clear, a factor of 1.8 over the grain at the vignette's
floor, far below anything that would light a room. It is applied **after**
`pack_data`, never inside it: `pack_data` multiplies by a camera-distance
haze (`exp(-0.05 * vd)`) that has nothing to do with hearing and would eat
the floor at exactly the ranges where the law was already failing.
`u_presence` is a *material* uniform — a property of the mood layer every
source is drawn through, not of any one source — and, like both instance
uniforms, defaults to 0.0 so an unpushed skin fails visibly dim. The
muffle's failing direction is load-bearing: defaulted to 1.0 it would
render a three-wall source as bright as one in the room and silently void
the detail theorem (§7), whose whole precondition is
`muffle <= SOURCE_THROUGH`.

## 7. The first wall takes a source's identity

The hearing pass draws with two independent mechanisms: silhouettes from a
Laplacian of packed camera distance (**SHAPE** — that something is there)
and creases from per-vertex label differences (**DETAIL** — what it is: the
fan's blades against its guard, the radio's dial against its case). They
used to fuse into `max(sil, crease)` under one shared reveal, and the
distinction was gone. `rust/src/render/detail.rs` separates the laws:
shape carries to a wave's full reach; a walled source's detail does not.

`DetailKnee` is a knee in units of REVEAL, and it is **derived, not
chosen**: `(SOURCE_THROUGH, SOURCE_THROUGH / LOW_KNEE_RATIO)` =
`(0.30, 0.60)`, reusing the crease knee's own ratio rather than declaring a
second one nobody would keep in step. Because `source_image` is
`muffle · max(wave, volume)` with both factors at most 1, a source seen
through one wall can never exceed `SOURCE_THROUGH` of reveal — which is
exactly where this knee's fade *begins*. The derivation buys a theorem:

> A source behind a wall can never draw a crease. For any wave, for any
> volume, by construction rather than by tuning.

You always know a source is sounding in there; past the first wall you stop
knowing it is a radio. `the_first_wall_takes_a_sources_identity`
(`detail.rs`) sweeps the whole input domain of `source_image` and breaks
the moment someone raises `SOURCE_THROUGH` or lowers the knee without
moving the other.

The knee's **scope** is the theorem's own precondition, and two playtests
narrowed it to exactly there. The first shipped composition gated *every*
crease in the game on this knee: a footstep's reveal peaks at 0.330 one
metre out — under the knee's own 0.30 floor — so a walking hero swept a
room whose corners, floor seams and face edges never drew. The second cut
gated everything the depth buffer calls an acoustic image, and a screenshot
rejected that too: an UNWALLED source is an image, so a quiet radio in the
open drew its chassis and antenna only inside a passing wave's wash, the
tear tracking the wave's own rim. The shipped gate is `seen_walled` — the
wall-table verdict on the *eye's* sight line, not "is an image" — and
everything else passes untouched (`hearing_post.gdshader`):

```glsl
float detail = seen_walled ? smoothstep(u_detail_knee.x, u_detail_knee.y, reveal) : 1.0;
```

`DetailKnee::gate` is the cargo twin of that branch. And the gate is
deliberately **not** folded into the crease knee: that knee responds to a
label *difference*, so making occlusion a function of it would make which
creases die depend on the graph colouring's incidental rung assignment —
the sideways coupling AGENTS.md forbids. Two knees, two inputs, one
composition in the shader.

## 8. The two shipped sources

| | **SoundFan** | **SoundRadio** |
|---|---|---|
| volume | 0.75 | **1.00** |
| reach (derived) | 9 m | **12 m** |
| spread | cone, `cos_half = 0.85` (~32°) | **even** |
| aimed by | a head oscillating `±0.85 rad` at 0.55 rad/s | nothing — it has no front |
| cadence | 0.4 s | 0.7 s |
| wave speed | 4.5 m/s | 5.0 m/s |
| slot pressure | 10.0 | ≈ 6.3 |
| semantic roles (`role_count` = 2) | shell (housing, guard), moving (blades) | case, fascia (dial, grille, antenna) |
| preview labels (`render::labels::Role`) | Shell 0.33, Moving 0.60 | Case 0.05, Shell 0.33 |
| moving parts | pivoting head (with a collider that swings), spinning blades | none |

The preview labels are what a source wears **standing alone** — dragged
into an empty editor scene. Inside a level, each placed instance's roles
join the separation graph as distinct classes and render with the
graph-coloured labels the level bakes back through `set_role_labels`, so
two touching copies of one source cannot melt merely because their role
names match. The `Role` table lives in `rust/src/render/labels.rs`;
`Case` 0.05 is the one grandfathered label below the sRGB-safe band
`[0.15, 0.96]`, and it is only ever a standalone preview.

The fan's head carries a **real collider that pivots with it**, so the cane
and echo rays strike the fan where it actually points.

Slot pressure is the budget every voice is held to:
`(reach / speed + fade_tail(SOURCE_KIND)) / cadence` — a wave occupies its
pool slot for its ring time plus its kind's tail (2.0 s for kind 3,
`rust/src/pulse_pool.rs::fade_tail`), and a new one is born every cadence
(`Voice::slot_pressure`, `rust/src/sound_source.rs`). A voice that can
never sound costs zero. Each shipped source is pinned at or under 12
concurrent slots, and the two together must leave the 64-slot pool at
least half of itself
(`radio_wave.rs::both_sources_together_leave_the_pool_room_to_breathe`).

## 9. Adding a third source

1. Write a pure module beside `fan_wave.rs` / `radio_wave.rs` holding its
   shipped `Voice` (and any clockwork), with cargo tests for the laws that
   make it *that thing*.
2. Write `rust/src/nodes/<thing>.rs`: a `#[derive(GodotClass)] Node3D` with
   `#[var] pulses`, `#[var] data_mat`, `#[export]` knobs defaulting to the
   shipped constants, a `SourceRig`, and a `_ready` that **refuses to build
   uninjected** (loudly — no silent nulls).
3. `#[godot_dyn] impl SoundSource for …`. Build limbs with
   `rig.limb(parent, mesh, role, ...)` — each limb names its semantic role
   index — so the standing image and the level's label assignment reach
   them; emit with `source::sound(...)`; forward `role_count`,
   `set_role_labels`, `role_label`, `next_emit` and `restore_appointment`
   to the rig.
4. Give each role a standalone-preview label from `render::labels::Role` —
   `Case`/`Shell`/`Moving` are shared across every source, because inside a
   level the placed instance renders with graph-coloured per-instance
   labels anyway, so a new source usually needs NO new label entry. A
   genuinely new part category adds one `Role` variant and one line in
   `role_label` (`rust/src/render/labels.rs`; see
   [Level and Objects](Mechanics-Level-and-Objects)).
5. Add `mod <thing>;` to `nodes/mod.rs`. **That is the only shared file you
   touch** — the level, the shaders and the composition root need nothing.
6. Test the two things that make it different from the others, in the waves
   it emits — not in its knobs. `game/tests/radio_test.gd` is the model.

## 10. Traps

- **A silent source must not ask the pool for a wave.** The pool refuses a
  zero-radius wave, and asking every cadence would be a steady drip of
  refusals in the log. `source::sound` gates on `volume.audible()`.
- **`_ready` order.** The level injects *before* it enters the tree, because
  children run `_ready` first and a source refuses to build uninjected. If
  you construct a source by hand in a test, set `pulses` and `data_mat`
  before `add_child`. Injecting a level that is already in the tree is
  refused loudly: by then derivation has pushed an empty wall table and
  coloured every label without the sources' anchor classes, and nothing
  later repairs either.
- **`wave_speed` and `cadence` carry range hints with positive minimums.**
  Volume and cone width are clamped in Rust; these two cross from the
  Inspector into the pool raw, and the pool rightly refuses a non-positive
  speed — once per beat, forever. The hint stops the state being authored.
- **A source that MOVES must report `sweep_margin`.** The level takes a
  source's anchor classes from the box its meshes fill at derivation time
  — one frame of a sweep. Without the margin, a prop just outside that still
  silhouette is never banned from the labels the moving part's role
  occupies, and the map's fault test (reading the same pose) reports clean
  when it should not.
- **`tick_sources` clones its handles** before iterating, because the muffle
  reads the level's wall table while the sources are being driven and the
  two must not borrow the level at once.
- Kind 3 is shared by every source, and as of 2026-08-14 it carries **no**
  wall-transmission privilege at all: `source_reveal_vis`
  (`game/shaders/data_core.gdshaderinc`) dropped its `typ` parameter
  entirely, so a source's wave stops at a wall exactly like the hero's own
  sounds. A per-kind escape hatch (`HUM_THROUGH = 0.55`) existed until then
  and was deleted outright from every Rust module and shader — see
  [Waves §4](Mechanics-Waves). Today `source_reveal_vis` is a 0/1 gate over
  `wall_blocked_from(src, world)`, which skips the one wall the wave is
  born inside — so a tap or an echo struck ON a wall still lights that
  wall's own near face — with `rust/src/sight.rs::reveal_visibility` as the
  cargo-pinned reference. `hearing_post.gdshader`'s shell loop asks the
  same predicate of the same origin, so the ring in the air and the
  surfaces it lights stop at one wall together. A source's standing
  silhouette is unaffected; that is a different law (§6) — its muffle even
  *counts* the birth wall — and it dims, never vanishes.
