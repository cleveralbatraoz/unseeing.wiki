# Mechanics — Waves

Everything audible in the world is a **pulse**: an expanding spherical
wavefront recorded in a fixed pool of 64 slots that both shaders read as
uniform arrays. The CPU never animates a wave. It records that a sound
happened, and the shaders derive ring position, reveal and fade from the
birth time.

Sources of truth: `rust/src/pulse_pool.rs` (the pool),
`game/shaders/pulse_pool.gdshaderinc` (the shader-side protocol),
`rust/src/sight.rs` (occlusion), `rust/src/echo_queue.rs`,
`rust/src/ray_fan.rs`, `rust/src/clustering.rs` (reflections).

---

## 1. The slot contract

`MAXP = 64`, fixed forever — it is the size of the uniform arrays both
shaders loop over *per pixel*.

| lane | contents |
|---|---|
| `u_ppos[i]` / `pos` | world origin of the sound |
| `u_pdat[i]` / `dat` | `(birth time, max radius, speed m/s, kind*10 + gain*9)` |
| `u_pdir[i]` / `dir` | beam direction xyz + `cos(half-angle)`; `w = -2` means omnidirectional |

Decoding in GLSL: `kind = floor(w / 10)`, `gain = mod(w, 10) / 9`. Gain is
clamped to `[0, 1]` at the door precisely because a raw value would bleed
into the kind digits.

`dat.x = -1` is the "no pulse ever lived here" sentinel.

### Precision law
Clocks and lifetimes live in `f64`; everything the shader sees narrows to
`f32` **exactly where the `Vector4` is built**, no earlier. Eviction and
expiry therefore compare full-width times while the packed lanes match the
uniforms bit for bit.

#### The observation split, and its measured bound
The debug layer
([Debugging and Observability](Engineering-Debugging-and-Observability))
reads slot times **back out of the f32 public lanes**, while `PulsePool::emit`
decided them on the f64 private shadow. The two therefore compare at
different precisions, and that is deliberate: the lanes are what the shader
reads, which is precisely the property you want when the renderer and the
CPU disagree. An observation that reported the f64 shadow would agree with
the engine and disagree with the picture.

The cost is bounded, and the bound was measured rather than assumed:

- `now` advances **once per frame** in `rust/src/nodes/game.rs`
  (`advance_clock`), and every emission within a frame shares that one
  value. So two distinct births are
  always separated by a full frame delta — ~16.7 ms at 60 fps.
- The f32 ulp at time `t` reaches 16.7 ms only at `t ≥ 131072 s`, about
  **36 hours** of continuous session. Below that, the narrowing can never
  reorder two births or merge them.
- The narrower case bites earlier: a slot whose `end` falls within ~1 ms of
  `now` may be reported Live instead of Expired, or the reverse, **for one
  frame** — from roughly **3 hours** in.

Neither is reachable in a play session or a test run, and both are
observation-side only: the engine's own eviction and expiry are unaffected,
because they still compare the f64 shadow.

### A wall occludes where it draws

An occluder is its wall's centreline inflated into a world XZ rect
(`sight::wall_rect`) **swept through the world Y span of the very box the
paint pass draws** — `sight::Occluder` carries the rect and the span together.

It carried only the rect until 2026-08-18, with every wall swept a global
`[0, WALL_H]` regardless of where it stood. Nothing constrains a wall's Y:
`level_plan::plan_wall_transform` normalises a wall's BASIS and carries
`origin.y` through untouched, and `wall_segment` then writes `(x1, z1, x2,
z2)` and discards the height at the one point it could have been noticed. No
placement law complains either — `sunken` measures against the floor's top
and stays quiet for anything resting on it or standing clear above it.

So a wall lifted with the gizmo left a **phantom barrier in the open air
beneath it** and an **unoccluded strip across its raised top**. Lift a level
ROOT and it is worse: floor, ceiling and walls rise together, every placement
law stays silent, and every occluder remains at world `[0, 3]` — entirely
below the map. `blocked_from` answers false everywhere and the barrier law
fails open across the whole level, without a word.

`contains` shared the bug and failed in the dangerous direction. A source
standing in open air UNDER a lifted wall was judged born *inside* it, so the
birth-wall skip disabled that wall for that source in every direction at
once — not merely in the phantom strip.

The span travels inside the occluder because a table of rects beside a table
of heights is two things that can disagree. `u_wall_y` reaches the shaders
beside `u_walls` as the second projection of one `Vec<Occluder>`, defaulted
to a zero-height span so a material nobody pushed loses the barrier law
loudly rather than looking right on this particular map. A wall whose world
box cannot be described takes `Occluder::NOWHERE` and keeps its slot, because
`wall_names()[i]` names `occluders[i]` and a hole slides every later name
onto the wrong wall.

One detail worth not undoing: `is_empty` is written `!(a <= b)`, never
`a > b`. Every comparison against NaN is false, so the negated form reads a
NaN lane as EMPTY while the other reads it as ordered and hands it to a slab
test where `t0 > t1` is also false — an occluder that swallows the level.

## 2. Pulse kinds

| kind | what | fade tail | reveal peak | shell peak |
|---|---|---|---|---|
| 0 | cane tap | 6.0 s | 1.0 | 0.50 |
| 1 | echo (secondary reflection) | 3.5 s | 0.9 | 0.45 |
| 2 | footstep | 2.5 s | 0.35 | 0.18 |
| 3 | **world source** (fan, radio) | 2.0 s | 0.8 | 0.50 |

Every kind stops dead at a wall, alike — see §4. Until 2026-08-14 kind 3
carried a wall-transmission privilege (`HUM_THROUGH = 0.55`, one wall left
55% of both the reveal and the shell); that privilege has been deleted
outright, from every Rust module and every shader.

A slot lives `max_radius / speed` (the ring time) **plus** its kind's fade
tail — and so, now, does the REVEAL it casts. Those two used to be different
lifetimes, which was a bug rather than a design: `reveal_at` had no end
condition at all, so a surface a wave had swept kept **0.068** of peak (a
tap) or 0.257 (a hum) until some later, unrelated sound happened to claim
that slot, and then went dark in a single frame. The visible life of a sound
was a property of the slot allocator. `rust/src/render/reveal.rs` owns the
envelope now — `flare(since_front, tail)` — and it reaches exactly zero at
the tail, at the same moment `PulsePool::emit` budgeted the slot for.

The shape is a fast strike flash plus a slow lingering half,
`1.3·e^(-t/0.25) + 0.5·e^(-t/3)`, and a sum of exponentials never reaches
zero on its own. What ends it is a **closing window**: flat at 1.0 through
the first three quarters of every wave's life, then a smoothstep to zero at
the tail. A window rather than a downward shift, because the decay is the
acoustic law and the tail is only the budget — subtracting the shape's own
tail value would also reach zero, but it would darken the whole curve by a
kind-dependent amount and make a cane tap and its own echo read differently
on one surface at one age (0.3144 against 0.2264, a 22-code split with no
cause in the world). `CLOSE_FRACTION = 0.25` in both languages.

The one time coordinate is `ga = age - dist / speed`, **seconds since this
wave's own front passed this point** — the only coordinate under which the
fade is the same law near the source and at full reach. `game/tests/
shader_contract_test.gd` reads `pulse_flare`'s four constants out of the
shipped GLSL and evaluates them against Rust across the domain, per kind,
because a `contains()` assertion cannot tell 1.3 from 1.0. Shorter tails on the recurring kinds keep `PulsePool::live_count` — the
shaders' per-pixel loop bound — small. That bound is *highest live slot + 1*
and spans holes, so it is not a census of live sounds; the debug snapshot
publishes it as `slot_scan_limit` under a name that cannot be mistaken for
one, beside a genuine `live_slots`
(see [Debugging and Observability §3.1](Engineering-Debugging-and-Observability)).

Kind 3 used to be a *privilege*: a standing source's WAVE was felt from
another room, muffled through a wall. That privilege is gone — every kind's
wave dies at a wall exactly alike (§4). What still sets a source apart is a
different, untouched law: its own standing SILHOUETTE remains visible
through a wall, dimmed rather than erased (`SOURCE_THROUGH`, see
[Sound Sources §3, §6](Mechanics-Sound-Sources)). A source in another room
is therefore visible but silent — you feel its shape before you can hear it,
and you hear it only once you share its room or stand where a doorway
carries a clear line to it.

Both halves of "silent" are enforced, and they were not always: the
surfaces a source's wave would light stopped at a wall from 2026-08-14, but
its travelling SHELL kept crossing until 2026-08-17, because the shell was
cut by a depth test against the eye rather than by a wall test from the
sound. That test agrees with the wall law only while the sound was made on
the camera's side of the world — never true of a source in another room —
so the only part of such a shell still drawn was the part that had leaked
through, sweeping over surfaces the same frame had set to zero. Both passes
now ask `blocked_from` of the pulse's own origin (§4).

### Eviction order
Expired slot → oldest slot of kind ≥ 2 (footsteps and source waves; both
recur, so both are cheap) → oldest of anything. A cane tap is never
sacrificed while a footstep is available.

## 3. Reflections — the heart of echolocation

`Pulses.emit_reflecting` (→ `WaveCore` → `ray_fan` + `clustering` +
`echo_queue`):

1. A primary sound samples the world with **real physics rays** from its
   origin — a golden-angle spherical fan, culled to the hemisphere in front
   of the birth surface's normal and cast from just off the surface (rays
   starting *inside* the struck collider leak through into the acoustic
   shadow and answer from places the wave never reached).
2. Hits are **clustered** per 0.9 m cell so a flat wall answers as a few
   points rather than hundreds, ranked in a deterministic total order.
3. Each surviving point becomes a scheduled **echo**, fired at exactly the
   instant the primary wavefront arrives there (`t = distance / speed`).
4. Echoes never spawn further echoes.

Parts in the wave's shadow receive no rays and stay silent. **Absence of
echo is information** — it is how the world's shape is communicated.

Physics context: with a space state this must run inside the physics tick.
`UnseeingPlayer` queues waves for exactly this reason — and so does
`WaveObserver`'s reflection explainer, which is why it is a
request/collect pair rather than a plain call
([Debugging and Observability §6](Engineering-Debugging-and-Observability)).
That explainer will tell you, ray by ray, why a surface stayed silent.

## 4. Occlusion — walls, analytically

Depth answers exactly one question here, and it is not this one. A source's
skin writes its depth inside the always-on-top band — `ALWAYS_ON_TOP` minus
up to `SOURCE_BAND = 1.0e-3`, a width derived rather than chosen
(`rust/src/render/depth.rs` states both bounds as functions) — so
`depth_is_acoustic_image` in `pulse_pool.gdshaderinc` says **whether a
fragment is an acoustic image** with one exact comparison — measured on
three drivers across both targets, desktop GL and WebGL2, and still ORed
with the older wall-table inference because three drivers are not every
driver. What depth can never say is **what stands
in front** of an x-rayed pixel: there the buffer holds the source's own
faked value, not the occluder's. So walls occlude **analytically**, by
testing wall boxes against a straight line. `rust/src/sight.rs` is the
cargo-pinned reference; the GLSL in `pulse_pool.gdshaderinc` is its literal
transliteration, and `game/tests/data_skins_test.gd` pins the two against
each other line by line.

### The wall table
A wall's occluder is its centerline segment inflated into a world XZ rect
(`min_x, min_z, max_x, max_z`), swept through its **own** world Y span —
`u_wall_y`, pushed beside `u_walls` as the second projection of one
`Vec<Occluder>`, so rects and spans cannot desync in order, length, or
under truncation (§1 tells the lifted-wall story this replaced):

- padded by a wall half-thickness (`WALL_T = 0.15`,
  `rust/src/level_plan.rs`),
- **shrunk** by `RECT_SHRINK = 0.05` (`rust/src/sight.rs`) so a prop
  standing flush against a wall face is never self-shadowed by contact
  grazing. The value answers a second caller: `hearing_post` reconstructs
  its wall-test endpoints from the packed B channel, already pulled one
  whole quantum toward the eye (`probe_distance`), and the shrink absorbs
  whatever measured error exceeds that bias — the composed guard is
  1.955 nominal codes (`channel::guard_codes`) against a recorded worst
  of 1.6, gated live by `tap_error_probe`. The old half-gap model
  (`recon_eps`) was refuted by that same probe and survives only inside
  a deliberately conservative budget ceiling (issue #55). The shrink was
  0.03 while distance was packed into the whole channel; the band packing
  made each code worth 81% more metres. A wall is `2 * WALL_T` = 0.30 m
  thick, so the occluder keeps 0.20 m across,
- both parametric ends of the sight line ignored by `GRAZE_EPS = 0.001`
  (`rust/src/sight.rs`) so neither the camera nor the shaded fragment
  counts a surface it merely touches.

Walls are not the whole table. Any solid standing floor to ceiling and at
least `2 * WALL_T` across is admitted by **geometry, never node class**
(`level_plan::spans_the_corridor`), entering from its own world footprint
(`sight::Occluder::from_bounds`) rather than an inflated centerline. On the
shipped map that is 19 authored walls plus 7 pillars — 26 occluders — while
the standpipes, a third too narrow, are refused and stop no wave.

`MAXW = 32` slots (`rust/src/sight.rs`). `WaveLevel` is loud about the
ceiling before it is hit as well as after (`level_plan::occluder_budget`)
and truncates to it; the GLSL loops `break` at `u_wall_count`, so unused
slots cost only uniform-buffer bytes.

### The three tests

| function | question |
|---|---|
| `near(from, to, rect)` | could this segment possibly reach that rect? An **exact** XZ-bounding-box pre-rejection — four comparisons in front of the slab test. No false negatives (a segment that crosses a rect has a point inside it, so their boxes must overlap). |
| `entry(from, to, occ)` | **where** the segment first enters the wall box, as a fraction of itself — the classic three-slab test over the wall's own Y span, clamped to the graze-free window, reporting the `t0` it always had. Total on axis-parallel directions. |
| `crosses(from, to, occ)` | a reading of `entry` — the two can never disagree about whether a wall is in the way while disagreeing about where. |
| `contains(occ, p)` | is the point inside the wall box, over that wall's own sweep? |

and the readers built from them:

- `crossings(from, to, …)` — the **camera** occluder count. Every wall the
  line pierces. Read on the CPU only, once per frame per source:
  `WaveLevel::source_muffle` counts walls with it — and, against a separate
  prop table the shaders never see, props — for the silhouette muffle. This
  is a *visibility* law: it asks what the eye can see, never what a wave
  could reach. Its GLSL counterpart is `wall_any_crossing`, a first-hit
  **bool**: all four of its call sites (the outline cap's edge probes)
  compared the old count `> 0` and threw it away, so nothing in GLSL counts
  any more.
- `first_entry(from, to, …)` and `visible_air(from, to, …)` — where the
  eye's view of air **ends**: the nearest wall entry along the segment, and
  the distance law folded from it. `hearing_post` computes it once per
  pixel (`wall_first_entry`) as `air_d` — the ring cut — and as
  `seen_walled`, the scope of the detail knee
  ([Rendering](Mechanics-Rendering)). See "The ring cut is a distance"
  below.
- `crossings_from(from, to, …)` — the **source** occluder count. The same
  as `crossings`, but skipping any wall that `contains` the origin, so a
  tap struck flush on a wall still lights that wall's own near face. Now
  read only by `explain_ray`, the observability oracle.
- `blocked_from(from, to, …)` — the source occluder as a **bool** (GLSL
  `wall_blocked_from`), and the one both wave passes actually ask. A wall
  is a barrier, not a fade, so nothing needs the count: it returns on the
  first wall it finds. `data_core.gdshaderinc` asks it of the surfaces a
  wave lights and `hearing_post.gdshader` asks it of the ring in the air,
  both keyed to the pulse's own origin. Before 2026-08-17 the shell had no
  source-keyed test at all and a source's ring still crossed walls.

The camera and source occluders differ *only* on the birth wall. That
asymmetry is deliberate and tested.

### The reveal gate

A wall is a **barrier**, not a muffle, to every wave's reveal, whatever kind
made it. Two pure, cargo-pinned functions in `rust/src/sight.rs` state the
law, and the composition is what the shader transliterates:

```rust
pub fn blocked_from(from: Vector3, to: Vector3, occluders: &[Occluder]) -> bool {
    occluders
        .iter()
        .any(|occ| !contains(*occ, from) && crosses(from, to, *occ))
}

pub const fn reveal_visibility(blocked: bool) -> f64 {
    if blocked { 0.0 } else { 1.0 }
}
```

`1.0` with a clear line from source to lit point, `0.0` the instant any wall
stands between them — a **gate**, not an exponent, so two walls extinguish
exactly as one does; there is nothing left to compose. Neither takes a
`kind` parameter: a cane tap, its echoes, a footstep and a world source's
wave are all cut crisp alike, and a parameter that could not change the
answer would be a lie about the function's domain. `reveal_visibility` takes
the PREDICATE rather than a crossing count for the same reason — a count
would imply the answer could depend on how many walls stood there.

`blocked_from` skips the wall the source is born inside, so a sound struck
flush on a wall still lights that wall's own near face, and it returns on
the first wall it finds: nothing downstream needs the count, and the hearing
pass pays this walk per fragment per live pulse per sphere root.
`crossings_from` survives beside it, reporting the count for `explain_ray`.

`game/shaders/data_core.gdshaderinc`'s
`float source_reveal_vis(vec3 src, vec3 world)` is this law's literal GLSL
transliteration — note it takes no `typ` either — held in step by
`game/tests/shader_contract_test.gd`.

A source still lights the **next room through a doorway**: reveal has
always been a straight-line test from source to lit point, never a
diffusion, so a point reachable only around a corner already received
nothing before this change, and a doorway (an opening in the wall table)
still passes the line while a solid wall still blocks it. "Same room or a
clear line through a doorway" is existing geometry, not new behaviour.

The constant this law replaced, `HUM_THROUGH = 0.55` (formerly declared in
`pulse_pool.gdshaderinc`, mirrored in `level_plan.rs`), granted kind 3 a
per-wall survival fraction for both the reveal and the shell in the air. It
no longer exists in any Rust module or shader file, and
`RayExplanation::wave_transmission` (`rust/src/observe/ray.rs`, reported by
`WaveObserver.explain_ray` under the key `"wave_transmission"`) reports the
gate's answer directly — `1.0` or `0.0`, never a fraction — replacing the
former `hum_transmission` field.

This gate governs only a wave's **reveal**. A source's own standing
**silhouette** is a separate, deliberately untouched law:

| constant | value | where | meaning |
|---|---|---|---|
| `SOURCE_THROUGH` | 0.30 | `rust/src/level_plan.rs` | how much of a source's own SILHOUETTE survives one wall — dimmer than its waves, so a source felt through a wall is a faint ghost. `level_plan::source_muffle` composes `0.30` per wall and `prop_through() = √0.30` per non-spanning prop — a prop stops no wave but takes half a wall's decibels from the standing image, so two props cost exactly one wall. |

See [Sound Sources §3, §6](Mechanics-Sound-Sources) for how the silhouette
law works and stays visible through a wall while the wave it belongs to does
not. Gating that visible-but-silent silhouette on having once heard the
source is a separate, already-approved future change — not part of this
law.

### The ring cut is a distance

The shell a wave draws in the air is cut twice, by two different laws.

The WAVE's law is the same `blocked_from` above: the ring exists only at a
point the sound could reach from its own origin, so `hearing_post`'s shell
loop asks `wall_blocked_from` of `u_ppos[i]` — the same predicate, keyed to
the same origin, that `source_reveal_vis` asks of the surfaces the ring
lights. It is paid last on purpose, behind the disc, distance, depth and
cone rejections, because it is a per-fragment wall walk per live pulse per
sphere root.

The CAMERA's law is one comparison against a **distance**, never a flag:
`air_d` — how far the eye can see air along this ray — folds everything
that ends the view (the visible surface, the nearest wall the ray enters)
with a minimum, and a sphere root survives only while `t < air_d`.
`sight::visible_air` is the cargo-pinned law over `first_entry`; the GLSL
`wall_first_entry` computes the entry fraction once per pixel. This shipped
as the surface compare ORed with a walled *flag*, and the OR was a real
defect: a boolean is fragment-constant, so it killed every root at the
pixel — and because an x-rayed source's skin takes the pixel from the wall
behind it, a source seen through a wall punched a source-shaped hole in
rings that had every right to be drawn, in the hero's own air.

The endpoint every wall test receives is the **biased probe**, never the
raw reading. The hearing pass reconstructs the visible point from the
packed B channel — distance lives in `[SAFE_FLOOR, 1]`, `459/1023`, the
55.1% of the channel that survives the pipeline's transfer
(`TRANSFER_FLOOR`, `rust/src/render/channel.rs`) — and an in-band reading
can come back up to +0.88 codes high (`game/tests/probe/tap_error_probe.gd`),
+62 mm at the shipped range: past `RECT_SHRINK`, so an endpoint at the raw
reading can land *inside* the wall a lit surface stands against, and the
pixel then reads as a source seen THROUGH it (`occlusion_probe` case 8).
`probe_distance` (`rust/src/render/channel.rs`, transliterated in
`pulse_pool.gdshaderinc`) pulls the endpoint back one whole quantum —
`WORST_STEP_CODES = 1.25` nominal codes, the widest gap
`platform_probe`'s full ladder measured on any driver, 0.0887 m at the
shipped range — and `RECT_SHRINK` covers the rest: the composed guard is
1.955 codes (`channel::guard_codes`) against a recorded worst error of
1.6, and `tap_error_probe` gates its live measurement against the guard as
derived. No legal reading overshoots by more than the gap, so the probe
never passes the true surface, while an x-rayed source keeps its crossing —
it stands metres past the wall that hides it. The ring cut itself keeps the
**unbiased** `scene_d`: rings die at the surface, not nine centimetres in
front of it.

## 5. Cost model

The per-fragment reveal loop is the renderer's hot path:

```
for each live pulse:
    radius gate (cheap; culls most pulses per fragment)
    death gate  (ga >= tail: the wave is over here — one subtract, one compare)
    cone gate   (a directed source's wash: skips the rest entirely)
    bound gate  (EXACT: this pulse cannot beat what is accumulated)
    for each wall: near() then crosses()
```

So the worst case is `O(live pulses × occluders)` per fragment, bounded per
pulse by the radius and death gates. The shipped map holds 26 occluders (19
authored walls plus 7 spanning pillars); the pool typically carries ~10–20
live slots. `near()` exists because that product grows with the map, and it
refuses a distant wall in four comparisons rather than three divisions.

The hearing pass additionally runs `wall_first_entry` **once per pixel**
unconditionally (it yields both the `air_d` ring cut and `seen_walled`),
asks `wall_blocked_from` per surviving sphere root — deliberately last,
behind the disc, distance and cone rejections — and runs up to four
`wall_any_crossing` walks at edge pixels only, each behind an exact
depth-texture test.

If a weak-GPU measurement ever demands more, the documented next step is an
angular/polar shadow map — not micro-tuning this loop.

## 6. Slot budget

A source's steady-state slot pressure is
`(reach / speed + fade_tail(3)) / cadence`, exposed as
`Voice::slot_pressure()` and asserted per source (≤ 12) and for the world's
sources together (≤ 32 of 64). Shipped: fan 10.0, radio ≈ 6.3.

That headroom is not decoration. The pool is shared with the hero's own
taps, echoes and footsteps, and a greedy source would evict them — which
would literally blind the player.
