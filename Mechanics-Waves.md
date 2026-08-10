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

- `now` advances **once per frame** in `game/scripts/main.gd`, and every
  emission within a frame shares that one value. So two distinct births are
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

## 2. Pulse kinds

| kind | what | fade tail | reveal peak | shell peak | passes walls? |
|---|---|---|---|---|---|
| 0 | cane tap | 6.0 s | 1.0 | 0.50 | no — cut crisp |
| 1 | echo (secondary reflection) | 3.5 s | 0.9 | 0.45 | no — cut crisp |
| 2 | footstep | 2.5 s | 0.35 | 0.18 | no — cut crisp |
| 3 | **world source** (fan, radio) | 2.0 s | 0.8 | 0.50 | **yes, muffled** |

A slot lives `max_radius / speed` (the ring time) **plus** its kind's fade
tail. Shorter tails on the recurring kinds keep `PulsePool::live_count` — the
shaders' per-pixel loop bound — small. That bound is *highest live slot + 1*
and spans holes, so it is not a census of live sounds; the debug snapshot
publishes it as `slot_scan_limit` under a name that cannot be mistaken for
one, beside a genuine `live_slots`
(see [Debugging and Observability §3.1](Engineering-Debugging-and-Observability)).

Kind 3 is a *privilege*, and it is the whole reason a blind hero can
navigate: a standing source is felt from another room. Everything the hero
themselves makes dies at a wall.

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

The always-on-top acoustic image corrupts the packed depth at its own
pixels, so nothing may lean on depth to decide what a wall hides. Walls
occlude **analytically**, by counting how many wall boxes a straight line
pierces. `rust/src/sight.rs` is the cargo-pinned reference; the GLSL in
`pulse_pool.gdshaderinc` is its literal transliteration, and
`game/tests/data_skins_test.gd` pins the two against each other line by
line.

### The wall table
A wall's occluder is its centerline segment inflated into a world XZ rect
(`min_x, min_z, max_x, max_z`), swept `y ∈ [0, u_wall_top]`:

- padded by a wall half-thickness (`WALL_T = 0.15`),
- **shrunk** by `RECT_SHRINK = 0.02` so a prop standing flush against a wall
  face is never self-shadowed by contact grazing,
- both parametric ends of the sight line ignored by `GRAZE_EPS = 0.001` so
  neither the camera nor the shaded fragment counts a surface it merely
  touches.

`MAXW = 32` slots. `WaveLevel` truncates to it and says so loudly; the GLSL
loops `break` at `u_wall_count`, so unused slots cost only uniform-buffer
bytes.

### The three tests

| function | question |
|---|---|
| `near(from, to, rect)` | could this segment possibly reach that rect? An **exact** XZ-bounding-box pre-rejection — four comparisons in front of the slab test. No false negatives (a segment that crosses a rect has a point inside it, so their boxes must overlap). |
| `crosses(from, to, rect, top)` | the classic three-slab segment-vs-AABB test, clamped to the graze-free window. Total on axis-parallel directions. |
| `contains(rect, p, top)` | is the point inside the wall box? |

and two counters built from them:

- `crossings(from, to, …)` — the **camera** occluder. Every wall the line
  pierces. Used for the source-silhouette muffle and the player-shell cut.
- `crossings_from(from, to, …)` — the **source** occluder. The same, but
  skipping any wall that `contains` the origin, so a tap struck flush on a
  wall still lights that wall's own near face.

The two differ *only* on the birth wall. That asymmetry is deliberate and
tested.

### Transmission constants

| constant | value | where | meaning |
|---|---|---|---|
| `HUM_THROUGH` | 0.55 | `pulse_pool.gdshaderinc`, mirrored in `level_plan.rs` | how much of a source's WAVE survives one wall — both the shell in the air and the reveal it washes on the far side |
| `SOURCE_THROUGH` | 0.30 | `rust/src/level_plan.rs` | how much of a source's own SILHOUETTE survives one wall — dimmer than its waves, so a source felt through a wall is a faint ghost |

Both compose as `k^n` for `n` walls. Player sounds transmit at 0.

## 5. Cost model

The per-fragment reveal loop is the renderer's hot path:

```
for each live pulse:
    radius gate (cheap; culls most pulses per fragment)
    cone gate   (a directed source's wash: skips the rest entirely)
    bound gate  (EXACT: this pulse cannot beat what is accumulated)
    for each wall: near() then crosses()
```

So the worst case is `O(live pulses × walls)` per fragment, bounded per
pulse by the radius gate. The shipped map holds 19 walls; the pool typically
carries ~10–20 live slots. `near()` exists because that product grows with
the map, and it refuses a distant wall in four comparisons rather than three
divisions.

The hearing pass additionally runs `wall_crossings` **once per pixel**
unconditionally (`seen_walled`), plus four more at edge pixels only.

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
