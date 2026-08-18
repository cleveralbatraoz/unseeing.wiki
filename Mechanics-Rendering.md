# Mechanics — Rendering

Two passes. The first never draws anything a human would recognise; it
writes **data** into colour channels. The second reads that data off the
screen texture and produces every pixel the player ever sees.

Sources of truth: `game/shaders/pulse_pool.gdshaderinc` (the shared
protocol), `data_core.gdshaderinc` (shared fragment machinery),
`data_pass.gdshader` (world), `data_xray.gdshader` (sources),
`hearing_post.gdshader` (the hearing pass), `game/scripts/main.gd` (wiring),
`rust/src/render/{faces,superface,labels,paint}.rs` (the superface label
law and the derive-time bake that fills G — the **rendering subsystem**,
decoupled from object/placement logic since the 2026-08-12 superface
campaign).

---

## 1. The channel protocol

Every data-writing skin packs the same three numbers (`pack_data` in
`data_core.gdshaderinc`):

| channel | contents |
|---|---|
| **R** | **reveal** — how recently and strongly a wave swept this point, modulated by the nervous-light flicker and faded with camera distance |
| **G** | **the superface label** — a per-VERTEX value baked into each mesh's `CUSTOM0.x` by the derive-time paint pass (`render::paint`) and carried straight through as the varying `v_label`; `pack_data` returns it unmodified. No per-instance uniform, no normal-derived fallback — every object's G comes from its own geometry, never an override |
| **B** | **camera distance** / `DIST_PACK_RANGE` (40 m), clamped |

Distance is packed on purpose rather than read from the depth texture, and
the reason is now half measured and half still assumed. **The depth texture
IS live in desktop Compatibility** — `depth_texture_probe` reads real
reversed-Z depth out of it, 0.0158 at three metres against an analytic
0.01585 — so the blanket claim that it is unreliable here, which this page
and `data_core` both carried for months, was wrong about the desktop. It
stays unmeasured on WebGL2, which is a first-class target. And B would carry
distance regardless, for a reason the depth texture could never serve: the
outline pass takes a **Laplacian across five taps**, which wants distance in
a channel it can sample, not a value it must unproject per sample.

### What one channel actually holds

`CHANNEL_LEVELS = 1024` — RGB10_A2, and **measured**, not assumed
(`rust/src/render/channel.rs`, gated by `channel_probe`). The project had two
stories about this: the brief said 8-bit LDR and an earlier probe claimed
RGB10_A2. It matters because `hearing_post` rebuilds a world point from B and
asks the wall table about it, and the only thing keeping a real wall's
reconstructed point OUTSIDE the wall it stands against is
`sight::RECT_SHRINK` — a 0.02 m tolerance chosen for something else entirely
(so a prop standing flush is not self-shadowed by contact grazing).

| | one B code | worst reconstruction error | vs `RECT_SHRINK` |
|---|---|---|---|
| 8-bit (the brief's claim) | 0.157 m | 78 mm | **broken 4x over** |
| 10-bit (measured) | 0.0391 m | 19.55 mm | holds by **0.45 mm** |

The two laws pull against each other: `pack_range_budget` tells a designer to
RAISE `DIST_PACK_RANGE` when the map outgrows it, and
`channel::reconstruction_budget` refuses the range at which B can no longer
be trusted. They cross at **40.92 m**, against a shipped 40.0 and a map
diagonal of 39.73.

Measuring this took two attempts, and the first one was wrong in a way worth
repeating: a single test value sits at one arbitrary place on the
quantisation grid, and that alone moves the answer a full bit. `0.5 x 1023 =
511.5` lies exactly between two codes, so half a code still crosses a
boundary there, while `0.25 x 1023 = 255.75` does not — the same buffer
reported 2^-11 at 0.5 and 2^-10 at 0.25. The probe now sweeps seventeen bases
and demands every one separate.

**The old per-instance protocol is gone outright, not superseded.** Before
2026-08-12 G carried a flat `u_oid` instance uniform when the level's
graph-colouring assigned one, or else a value derived from the vertex
normal (`0.5 + n.x*0.30 + n.y*0.17 + n.z*0.09`) as a fallback for anything
unpainted. Both are deleted: `u_oid`, every
`set_instance_shader_parameter("u_oid", …)` push, and the normal-derived
branch in `pack_data`. `varying vec3 v_nworld` is gone with the fallback
that was its only reader; `v_world` survives (still needed for the reveal
loop and the x-ray edge clamp) but no longer feeds G. `shader_contract_test.gd`
pins that no shader file in the tree mentions `u_oid` anywhere.

## 2. The two skins

Both skins `#include "res://shaders/data_core.gdshaderinc"` and share the
reveal loop, the label varying, and the wall table. They differ in exactly
three things.

| | `data_pass` (WORLD) | `data_xray` (ACOUSTIC IMAGE) |
|---|---|---|
| worn by | walls, props, slabs, the cat, the hero's body and cane | every sound source |
| render mode | `cull_disabled` | **`cull_back`** (mandatory — under an always-pass depth test a mesh's own back faces would stomp its front faces in draw order) |
| depth | real write + test | `DEPTH = source_depth(distance)` — inside the always-on-top BAND |
| standing image | `u_base` (material-wide; 0 for the world, 0.85 for the cane) | `u_source_volume` **and** `u_source_muffle` (**instance** uniforms, per source per frame) |

Both skins' `vertex()` sets `v_label = CUSTOM0.x` — one line, identical in
both files, reading the label the paint pass already baked. `v_world` stays
a **true** world value even while the rasterised depth is faked, so the
distance in B never lies; the label in G needs no such care, since it rides
the vertex attribute straight through regardless of what DEPTH claims.

### The perceptual ladder is draw order
Both skins stay in the **opaque** pass (only opaque surfaces reach the
screen texture the hearing pass reads), where the sort key is
`render_priority` first. The world sits at priority 0, sources at 20, so
once a source fakes its depth to always-pass, draw order lays its acoustic
image over the world.

### Which layer is this pixel?

The hearing pass has to know whether the surface at a pixel is an acoustic
image drawn over the world or a real surface — it drops player rings over an
x-rayed source, and caps that source's outline to its own dim reveal so it
cannot borrow the lit wall behind it.

It used to **infer** that: rebuild a world point from B, ask the wall table
whether a wall stands there. The inference is incomplete, and the gap is
exactly the shipped `Radio` behind `RadioPillar` — `WaveProp`, `WaveColumn`
and `WaveWedge` are in no occluder table anywhere, so a source hidden behind
a prop was missed, its rings uncut and its outline borrowing the pillar's
brightness.

It now **asks**, with one comparison:

```glsl
bool depth_is_acoustic_image(float depth) {
    return depth >= ALWAYS_ON_TOP - SOURCE_BAND;
}
```

The source skin is opaque and writes its `DEPTH` inside the always-on-top
band, so a fragment landing in that band IS a source — no table, no
reconstruction, no inference.

Two other designs were tried and refuted first, and both refutations are
worth keeping. Writing a layer sentinel into the unclaimed **ALPHA** lane is
closed by documentation: `ALPHA`, if read from or written to, moves a
material to the transparent pipeline, and transparent materials cannot appear
in `hint_screen_texture` — which IS this pass, so every source would vanish
from the only buffer that builds the image. The depth texture looked closed
too, by the standing claim above; it is not, and `depth_texture_probe`
measures all four facts that matter, including that declaring
`hint_depth_texture` beside `hint_screen_texture` costs the screen read
nothing.

The depth test is **ORed** with the old inference rather than replacing it,
because the measurement is desktop GL and WebGL2 is unmeasured. Where the
depth texture lives, the layer test is exact and finally covers props; where
it is dead, the term is false everywhere and the pass degrades to precisely
its former behaviour. Better where measured, never worse anywhere.

### The acoustic-image layer is a BAND, not a sheet
A *constant* always-on-top depth only works while the world holds one
source. Two images writing the same value resolve against each other by
opaque draw order alone, and Godot sorts opaque surfaces near-to-far — so
the **nearer** source draws first and the farther one, passing `GEQUAL` on
an equal value, paints over it. So:

```glsl
const float SOURCE_BAND = 1.0e-3;
float source_depth(float dist) {
    return ALWAYS_ON_TOP - SOURCE_BAND * clamp(dist / DIST_PACK_RANGE, 0.0, 1.0);
}
```

Every source still beats every world fragment, while sources — and a single
source's own overlapping limbs — resolve by true distance.

**The width is derived, not chosen**, and `rust/src/render/depth.rs` owns
both bounds as cargo-tested functions rather than asserting a literal:

- **wide enough to ORDER.** The band is quantised by the 24-bit depth buffer
  and, identically, by f32's own `2^-24` ULP near 1.0, so it carries only
  `band × 2^24` distinct values across `DIST_PACK_RANGE`.
  `band_resolution(1e-3, 40) = 2.4 mm`, comfortably under
  `MIN_SOURCE_LIMB_GAP` — the 12 mm between the shipped fan's guard torus
  and its blade paddles.
- **narrow enough to stay UNREACHABLE.**
  `deepest_world_fragment_in_band(1e-3, 0.05, 60) = 0.050050 m`: a world
  surface must stand 0.05 mm past a near plane that already clips
  everything closer. The camera's near and far planes live in that same
  module, because this bound is a statement about them.

Four orders of magnitude separate those bounds, which is why the value was
wrong for a long time without looking wrong. It was `1.0e-5` until
2026-08-18 — **168 codes over 40 m, one every 0.238 m** — so every limb of
the fan wrote the same depth and resolved by opaque draw order, and because
a blade's sort key moves as it spins, the creases on the fan head reshuffled
instead of rotating.

### The depth hack, and why it is a fragment write
`ALWAYS_ON_TOP` is the window depth of the near plane (~1.0 under Godot's
reversed-Z), written from the **fragment** shader so every fragment passes
the `GEQUAL` depth test. It must **never** be a vertex `POSITION.z`
override: faking clip z defeats near-plane clipping, and geometry crossing
the camera plane (a source you walk right up to) rasterises as projective
full-screen sheets that stamp garbage over the whole data buffer. This was
learned the hard way; `data_skins_test.gd` pins it.

## 3. The reveal loop (`reveal_at`)

Per fragment, over the live pulses:

```
radius gate:   skip if dist > min(speed*age, max_radius)
ga     = age - dist/speed        ← seconds since THIS front passed HERE
tail   = pulse_fade_tail(kind)   ← the pool's own slot lifetime
DEATH gate:    skip if ga >= tail                       ← the wave is OVER
cone gate:     skip if outside a directed wash's cone
attenuation:   1 / (1 + dist² * 0.06)
flare  = pulse_flare(ga, tail)   ← already clamped to [0, 1]
bound  = flare * atten * cone * gain * peak
if (bound <= reveal) continue;                          ← EXACT early-out
reveal = max(reveal, bound * source_reveal_vis(source, world))
```

**A wave ends.** This is newer than it sounds: until 2026-08-18 the loop had
no end condition at all. `dist > min(radius, max_r)` freezes into the static
`dist > max_r` once a front has run its course, and the decay is a sum of
exponentials, so every point a wave ever swept kept **0.068** of peak (a tap)
or 0.257 (a hum) until some later, unrelated sound happened to reuse its pool
slot — the visible life of a sound was a property of the slot allocator. The
death gate now fires at exactly the moment `PulsePool::emit` budgeted the
slot for, and costs one subtract and one compare, ahead of the cone test and
the exponentials.

**The early-out is exact, but it is NOT the loop's affordability**, and this
page said it was. Since the barrier campaign made `source_reveal_vis` a 0/1
gate, `reveal` stays at exactly 0.0 on any fragment every in-range pulse is
walled off from, so `bound <= reveal` can never fire there: the fragments
that pay the full wall walk are precisely the ones in the room next door.
What bounds the loop is the radius gate and the death gate above it. The
accumulator is a `max` and `source_reveal_vis` only ever returns exactly
`1.0` or `0.0`, so `bound` — computed with that factor at its maximum — is an
upper bound on the pulse's contribution, and a pulse that cannot beat what is
already accumulated is dropped *before* the
per-fragment wall walk. No pixel differs; only the cost. It matters most for
an **even** source, whose sphere passes the cone gate in every direction.

`source_reveal_vis` is where the wall law lives, and as of 2026-08-14 it
takes no `kind` at all — `float source_reveal_vis(vec3 src, vec3 world)`:

- **every** sound is **cut crisp** at a wall, alike — a cane tap, an echo (a
  reflection is stopped by a wall like any sound; the reflection ray only
  decides where the echo is *born*), a footstep, and a world source's wave;
- `1.0` with a clear line from source to lit point, `0.0` the instant one
  wall stands in the way — a gate, not a fade. `rust/src/sight.rs`'s
  `reveal_visibility` is the cargo-pinned law this transliterates; see
  [Waves §4](Mechanics-Waves) for the doorway case and the untouched
  silhouette law.

Until 2026-08-14 kind 3 (a world source) held a transmission privilege —
`HUM_THROUGH = 0.55` per wall, applied when `typ > 2.5` — that let its wave
dim through a wall instead of stopping. That privilege, and the constant,
are gone from every shader and every Rust module.

The shader asks `wall_blocked_from` — a bool, not a count, because a wall is
a barrier and not a fade, so nothing downstream needs to know whether one
wall stood there or ten. It returns on the first wall it finds, and it skips
the wall the source is born inside, so a tap struck flush on a wall still
lights that wall's own near face. `rust/src/sight.rs::blocked_from` is the
cargo-pinned reference; `crossings_from` survives in Rust for the
observability oracle, which reports the count.

**The cone gate is placed before the wall loop deliberately.** It spares a
directed source's narrow sweep the per-fragment occlusion work over most of
the screen. Omnidirectional sounds (every hero sound, and the radio) pay the
loop wherever their radius reaches, which is correct — those *are* cut at
walls, like every other wave.

## 4. The hearing pass

A fullscreen quad glued to the camera (`extra_cull_margin = 16384` so Godot
does not frustum-cull the tiny quad it thinks it has). Its vertex shader
pins `POSITION` to the whole screen, ignoring the quad's 3D placement.

Everything the player sees comes from two ingredients plus a mood layer.

### Outlines
Five taps of the screen texture (centre + 4 neighbours):

```glsl
uniform sampler2D screen_tex : hint_screen_texture, filter_nearest;
...
lap  = |c_l.b + c_r.b + c_u.b + c_d.b - 4*c_c.b|   // SILHOUETTES: distance Laplacian
nrm  = |c_l.g - c_r.g| + |c_u.g - c_d.g|           // CREASES: per-face LABEL difference
edge = max(smoothstep(0.012, 0.03, lap),
           smoothstep(u_crease_knee.x, u_crease_knee.y, nrm))
reveal = max over the five taps of R
col    = vec3(edge * reveal)
```

**`filter_nearest` on `screen_tex` is load-bearing, not decorative.** The
data pass writes flat per-face labels with a hard step at every real seam.
A bilinear tap landing at an unlucky sub-pixel phase would blend two
neighbouring labels together, halving a genuine `MIN_SEP` (0.08) diff onto
a value the `smoothstep(0.04, 0.08, nrm)` knee never crosses — the seam the
label law exists to draw would vanish exactly where a wave revealed it.
Never remove it; `shader_contract_test.gd` pins the declaration as source
text.

### The superface law, at the shader

**This is the seam law in one line, and it changed shape on 2026-08-12.**
Before the superface campaign, G carried a flat per-*instance* object id
and the id budget was hand-managed per object
(`rust/src/oid_palette.rs`, now retired to its two surviving primitives).
Now G carries a per-*vertex* **superface label**, baked once at derive time
by `render::paint` from the merge law in `render::superface` and
`render::labels` — and the shader line above is unchanged, because the
whole point of moving the law upstream was that the hearing pass never has
to know the difference:

- **Merge** (two faces share ONE label, bit-for-bit): same axis, same
  outward-facing direction, planes coplanar within `COPLANAR_EPS` (`2e-3`,
  `render/superface.rs`) and their tangent rectangles overlapping by more
  than `PATCH_EPS` (`1e-3`). A junction cap merging into its partner's
  flank, a bookcase back merging into its sides' rear plane — flush,
  continuing surfaces melt into one silhouette, `nrm == 0` exactly, no
  seam, by construction rather than by luck.
- **Bends and steps still draw**: a room corner, a shelf edge, a crate's
  pierce line into a wall — anywhere the merged surface genuinely turns,
  the two faces are NOT merge candidates (different facing direction, or
  not coplanar), so they take labels at least `MIN_SEP` = 0.08 apart
  (`render/labels.rs`) and the crease draws at full strength off the same
  `smoothstep` knee as before.
- **Singletons** (a solid that overlaps nothing) keep one label across
  every face — one silhouette, no interior lines, the pre-superface look
  unchanged for the common case.
- **Creatures and sound sources never merge with the world.** Their labels
  come from a fixed role table (`render::labels::Role`/`role_label`), not
  the colouring, so the cat never melts into a wall it brushes and a
  fan's blades still draw against its own housing.

### The crease knee is the separation that allocated it

`MIN_SEP` decides how far apart two labels must be before a seam may draw
between them; the `smoothstep` above decides how brightly that gap actually
draws. They are one law seen from two ends, and until 2026-08-18 they were
two literals that never met — `labels.rs` said so in its own doc comment,
calling the GLSL "the actual authority", and shipped anyway.

The sharp direction is Rust-side: `MIN_SEP` is exactly the knob a maintainer
reaches for when the label band starves, and lowering it to 0.05 kept every
`separated()` test green while the shader went on fading over a knee it no
longer matched — the allocator handing out separations the renderer had
stopped drawing. `rust/src/render/crease.rs` owns the derivation now, and
`u_crease_knee` is pushed from it. `(MIN_SEP/2, MIN_SEP)` reproduces the old
`0.04 / 0.08` exactly, so no pixel moved.

`CreaseKnee` is a validated type rather than a pair of floats, because GLSL's
`smoothstep(lo, hi, x)` divides by `hi - lo`: an equal pair is a division by
zero and an inverted one fades a bright seam dark, so both are refused at
construction. Ordering is judged AFTER narrowing to f32, since two f64s a
billionth apart stay strictly ordered right up until they land in the same
lane the GPU holds. The shader's default is deliberately **not** the shipped
pair but `(0.0, 1.0)`, so a post material nobody pushed is loudly wrong.

### Every label is a rung of one ladder

Ten labels have to coexist in one rendered frame — the floor, the five
palette entries every wall, prop and source instance is coloured from, the
cat, the hero's body, the ceiling and the hero's cane — and nine gaps across
the 0.81-wide band leave **exactly 0.09** each. The spacing is forced, not
chosen, and `rust/src/render/labels.rs` owns the whole ladder, the palette
included:

| rung | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| label | 0.15 | 0.24 | 0.33 | 0.42 | 0.51 | 0.60 | 0.69 | 0.78 | 0.87 | 0.96 |
| owner | `Floor` | palette | palette | palette | palette | palette | `Cat` | `HeroBody` | `Ceiling` | `HeroCane` |

`Role::Shell` (0.33) and `Role::Moving` (0.60) deliberately **reuse** palette
rungs. They are standalone blueprint preview defaults — a source dropped in
the editor with no level around it — and a level derives per-instance labels
for those roles instead, so they never stand beside a palette-coloured wall
in a shipped frame. Twelve distinct labels do not fit in a band that holds
eleven, and these two are the pair that provably never needs its own rung.

Until 2026-08-18 the table was hand-picked and **broke its own separation
law twice**: `HeroBody` 0.82 against `Ceiling` 0.90 subtracts to
`0.079999983` in the f32 the shader actually compares, and `Ceiling` against
`HeroCane` 0.96 is 0.06 — half the knee — while the cane genuinely reaches
the ceiling (eye 1.6, `PITCH_LIMIT` 1.35 rad, `CANE_REACH` 1.7 → 3.26 m
against a 3.0 m ceiling), where the distance Laplacian is dead and the label
difference draws the seam alone. Nothing could have caught it: creatures,
the viewmodel and the palette never enter `paint_entries`, so the graph
colouring that enforces `MIN_SEP` everywhere else was structurally blind to
them, and the only test over the table was a per-row assertion that would
have agreed with any numbers whatsoever. The repair could not be local —
pushing the ceiling clear of the cane pushed the body into the ceiling, and
pushing the cat clear of that pushed it into the palette's top entry — which
is how the forced 0.09 ladder was arrived at. `labels::coexisting_labels`
now names the population and an all-pairs cargo test holds it; the gdUnit
side reads the same table back through `WaveCore.role_labels()` rather than
transcribing it.

Labels live in **`[0.15, 0.96]`**, the sRGB-safe band the platform research
behind the campaign measured directly: below ≈0.027 a value crushes to
zero on the RGB10_A2 screen texture's round trip, and 0.15 is comfortably
clear of that floor with margin to spare; 0.96 stays clear of the top.
**That rationale has an open question against it.** The browser smoke
gate's own G readback, taken through the real web export, shows the
channel arriving at the screenshot LINEARLY — `byte ≈ 255 × label`, with
no sRGB encode visible end to end (the numbers are on
[Build, Test, Deploy](Engineering-Build-Test-Deploy)). The two stories are
not reconciled: the research may have measured the desktop path, a
different point in the chain, or both, and nobody has re-measured desktop
since. The band stands either way — it has margin under both models this
page describes — but do not cite the ≈0.027 figure as a platform fact
without re-deriving it. (A third model, a decode-on-read that COMPRESSED
the low end, is ruled out by something simpler than the band: adjacent
palette entries 0.24 and 0.33 would arrive 0.045 apart, under the 0.08
crease knee, and the shipped game would draw no creases at all.)

**One label ships below the band, and exactly one**: `Role::Case` at 0.05,
the radio chassis, grandfathered from before the campaign. It is safe
where it stands rather than tolerated — every label a derive can hand out
clears `MIN_SEP` against it (`Floor` 0.15 by 0.10, its own `Shell` fascia
by 0.28, the whole world palette by 0.19 or more), and the web build's G
channel round-trips linearly enough that the 0.10 gap arrives as ≈0.094
and still saturates the crease. What comes CLOSER is never a label but a
placeholder ordinal — ordinal 0 is `0.0` — worn by ANY mesh a derive has
not painted: in the editor (where `derive` returns before painting), on a
solid the derive refused out loud, and on one added under the level after
`_ready`, since `derive` runs only from `ready` and nothing repaints
later. `Case` is the last of its kind: put new labels in the band.

Two touching SEPARATE solids still need labels `MIN_SEP` apart exactly as
the old per-instance protocol required.

Where that is proven is worth stating precisely, because the obvious
answer is wrong. `rust/src/observe/oids.rs::coplanar_label_faults` looks
like the check and is not: fed the level's own face census — the only way
anything calls it — the merge law and the census share one predicate and
one labels array, so a merge candidate reads the same array element twice
and `faults` is empty for any level, any geometry, any bug. It reports the
design's *impossible by construction* goal back at you, which is worth
having, but it reads no mesh and it cannot fail on a bad bake. The BAKE is
pinned by the tests that read real `ARRAY_CUSTOM0` bytes off the shipped
meshes and locate faces geometrically —
`map_test.gd::test_a_junction_style_pair_merges_its_cap_and_separates_its_corner`,
`map_test.gd::test_shipped_walls_clear_the_floor_and_ceiling_labels`, and
`map_test.gd::test_shipped_touching_boxes_draw_their_seam`, which compares
every distinct label of one touching solid against every distinct label of
the other (see
[Engineering — Debugging and Observability](Engineering-Debugging-and-Observability)).

### The x-ray edge clamp
An x-rayed source's outline must never borrow the brightly-lit wall behind
it. Its silhouette is a distance edge *shared* with that wall, so at edge
pixels the shader checks whether any of the five taps is a surface seen
through a wall (`wall_crossings(cam, point) > 0`) and, if so, clamps the
reveal to that tap's own dim value. Both sides of the silhouette — the
source's pixels *and* the wall pixels touching it — are capped.

This is why tapping the wall in front of a fan does not flare its outline.

### The shells
Per pulse, the shader ray-traces the sphere of radius `speed × age`
analytically (`disc = b² - (oc·oc - r²)`), takes both intersections, and:

- **two different laws cut a ring, and both are needed.** First the
  CAMERA's: every ring dies at the world, whatever kind made it, and none
  washes an x-rayed source seen through a wall —
  `if (t >= scene_d || seen_walled) { continue; }`. `seen_walled` is not
  redundant with the depth test: the always-on-top source skins corrupt
  packed depth at their own pixels, so `scene_d` alone cannot be trusted on
  a ray that reaches an x-rayed source through a wall. Until 2026-08-14 a
  source's own shell (`typ > 2.5`) was exempt from `seen_walled` and instead
  passed the world muffled by `HUM_THROUGH`; both the exemption and the
  constant are gone;
- then the WAVE's, after the cone rejection:
  `if (wall_blocked_from(u_ppos[i], hp)) { continue; }`, keyed to the
  pulse's own origin, the same predicate `data_core.gdshaderinc` asks of the
  surfaces that ring lights. `rust/src/sight.rs::blocked_from` is its
  cargo-pinned reference. **This is not redundant with the pair above, and
  removing it as per-fragment cost reintroduces the leak it closes.** Both
  camera-side terms answer "can the eye see this air", which coincides with
  "could the sound reach it" only while the sound was made on the camera's
  side of the world — never true of a world source in another room. Once
  such a source's sphere has grown past a wall, the view ray meets it at a
  NEAR root in FRONT of that wall, inside the hero's own air, where
  `t < scene_d` passes it: the one part of the shell the depth test still
  drew was exactly the part that had leaked through. Added 2026-08-17; the
  rendered probe measures it, and measures 0.043 against a 0.02 floor with
  the line removed;
- brightness is limb-darkened into a ring: `grz = 1 - |rd·sn|`, raised to the
  4th power, plus a diffuse `body` term (0.22 for a source, 0.05 otherwise —
  a constant source is a throb the whole room feels, not just a rim);
- multiplied by a value-noise "ink" so the line has grain rather than being
  a clean mathematical curve.

### Mood
`col += 0.006` (the void is not quite empty), a breathing vignette
(`u_breath = 1 + sin(t·0.5)·0.045`), and film grain.

## 5. Uniform wiring

`main.gd` owns five materials and pushes the same globals to all of them
each frame:

```
wave_mats = [data_mat, source_mat, cane_mat, body_mat, post_mat]
  u_time, u_flick               ← every frame, all five
  u_count, u_ppos, u_pdat, u_pdir ← every frame, from Pulses.apply
  u_walls, u_wall_count, u_wall_top ← once, from the level
  u_breath, u_grain_t           ← post only
  u_source_volume, u_source_muffle  ← per SOURCE LIMB, from tick_sources
```

`u_oid` is gone from this ladder — the label reaches G through the mesh's
own `CUSTOM0` vertex attribute now, baked once at derive time
(`render::paint`), never pushed as a per-frame or per-instance uniform at
all. The source image uniforms and `u_base` are untouched: a different protocol,
still real uniforms.

Membership in `wave_mats` is literally what makes a skin see the waves.
`wiring_test.gd` pins the ladder, the priorities and the skin identities.

## 6. Adding a skin

If you need a new data-writing skin: include `data_core.gdshaderinc`, set
`v_world` in the vertex stage and `v_label = CUSTOM0.x` alongside it, pick
your standing floor, and add the material to `wave_mats`. Do not
re-implement the reveal loop, do not reimplement the depth hack (it lives
once, in the core, and the test asserts no other file contains `0.999999`
or `POSITION =`). If your mesh is built in Rust and must carry real labels
(not a fixed role constant), it needs `CUSTOM0` painted by
`render::paint` — a mesh whose `CUSTOM0` was never written reads the
placeholder ordinal, not a real label, and `props_test.gd`'s
`is_between(0.15, 0.96)` pin is exactly the check that catches it.
