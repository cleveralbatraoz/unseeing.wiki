# Mechanics — Rendering

Two passes. The first never draws anything a human would recognise; it
writes **data** into colour channels. The second reads that data off the
screen texture and produces every pixel the player ever sees.

Sources of truth: `game/shaders/pulse_pool.gdshaderinc` (the shared
protocol), `data_core.gdshaderinc` (shared fragment machinery),
`data_pass.gdshader` (world), `data_xray.gdshader` (sources),
`hearing_post.gdshader` (the hearing pass), `rust/src/nodes/game.rs`
(`UnseeingGame`, the composition root that owns the five materials and
every uniform push — `main.gd` is gone with the rest of shipped GDScript),
`rust/src/render/{faces,superface,labels,paint}.rs` (the superface label
law and the derive-time bake that fills G — the **rendering subsystem**,
decoupled from object/placement logic since the 2026-08-12 superface
campaign), and `rust/src/render/{channel,crease,detail,silhouette,reveal}.rs`
(what one channel can hold, the three knees, and the reveal envelope).

---

## 1. The channel protocol

Every data-writing skin packs the same three numbers (`pack_data` in
`data_core.gdshaderinc`):

| channel | contents |
|---|---|
| **R** | **reveal** — how recently and strongly a wave swept this point, modulated by the nervous-light flicker and faded with camera distance |
| **G** | **the superface label** — a per-VERTEX value baked into each mesh's `CUSTOM0.x` by the derive-time paint pass (`render::paint`) and carried straight through as the varying `v_label`; `pack_data` returns it unmodified. No per-instance uniform, no normal-derived fallback — every object's G comes from its own geometry, never an override |
| **B** | **camera distance**, packed into the `[SAFE_FLOOR, 1]` band of the channel — `0..DIST_PACK_RANGE` (40 m) mapped onto the 55.1% that survives the pipeline's transfer (`pack_distance`; `rust/src/render/channel.rs`) |

Distance is packed on purpose rather than read from the depth texture, and
the old excuse for that is measured away. **The depth texture IS live on
both shipped targets** — `depth_texture_probe` reads real reversed-Z depth
out of it on desktop GL, 0.0158 at three metres against an analytic
0.01585, and `tools/measure_web_platform.sh` reads 0.9490 against an
analytic 0.9508 through the real web export, under SwiftShader and under
ANGLE on Apple Metal alike — so the blanket claim that it is unreliable
here, which this page and `data_core` both carried for months, was simply
wrong. And B would carry distance regardless, for a reason the depth
texture could never serve: the outline pass takes a **Laplacian across
five taps**, which wants distance in a channel it can sample, not a value
it must unproject per sample.

### What one channel actually holds

Three numbers describe it, and only the first is about the format
(`rust/src/render/channel.rs` owns all three; none is a guess).

**`CHANNEL_LEVELS = 1024`** — RGB10_A2, **measured**, not assumed (gated
by `channel_probe`). The project had two stories about this: the brief
said 8-bit LDR and an earlier probe claimed RGB10_A2. At 8 bits everything
below would be broken outright.

**`WORST_STEP_CODES = 1.25`** — what the whole path from `ALBEDO` through
the back-buffer copy and back out of `hint_screen_texture` actually
delivers, in units of one nominal code, measured by `platform_probe`'s
full ladder: each band writes a base on the left and base + step on the
right, the base sweeps down the column, and a pixel survives white only
where the two stayed distinct codes — read across EVERY row, laddered in
multiples of a nominal 10-bit step. The smallest step that survives at
every base is 1.25 nominal codes on Mesa/AMD desktop GL, 1.02 under
SwiftShader and under ANGLE on Apple Metal; the worst driver is the one
every derivation uses. The rest of the ladder says the probe reads a real
quantiser and not noise: a uniform 1/1023 grid must collapse half its
bases at a half step and a tenth of them at nine tenths, and the same run
measured 49.2% and 8.8%. The retired seventeen-base sweep missed all of
this because the collapse is rare — two bases in 649 on the AMD part —
and a power-of-two ladder could only ever answer 512 or 1024 anyway; it
answered 1024, and the real gap was 25% wider than the one being guarded
against.

**`TRANSFER_FLOOR = 0.4484`** — resolution is not accuracy. The two
numbers above bound the smallest DIFFERENCE the channel keeps and say
nothing about where a single value LANDS, and that is much worse: Godot
4.7.1's `gl_compatibility` pass puts every `ALBEDO` write through an sRGB
pair whose halves are not inverses (the cubic polynomial one way, the
exact power law back), and below about 28 nominal codes the channel does
not merely bend, it ANNIHILATES — everything written at or under 0.0274
came back exactly zero, so a wall one metre from the eye, packed as
`1/40`, read back as zero metres. The constant is a READING taken by
`tap_error_probe` through the LDR path the game actually renders, never a
model: a transfer model fitted to the HDR path put the floor at 0.2384,
nearly half the measured value, in the dangerous direction, for a cause
not yet identified.

So distance is packed into the part of the channel that survives:
**`SAFE_FLOOR = 459/1023`** — the measured floor rounded UP to the next
whole code, never to a prettier decimal (a compile-time bracket in
`channel.rs` holds it within one code of the reading) — and
**`BAND = 1 - SAFE_FLOOR`, 55.1%** of the channel. `pack_distance` maps
`0..DIST_PACK_RANGE` affinely onto `[SAFE_FLOOR, 1]`; the GLSL twins,
`DIST_SAFE_FLOOR` and `pack_distance`/`unpack_distance`, live in
`pulse_pool.gdshaderinc`. The cost is 45% of the codes: one
distinguishable step is now `40 x 1.25 / 564` = **0.0887 m** at the
shipped range (`channel::quantum`), and the gain the silhouette Laplacian
is scaled by is `range / BAND` = **72.55 m** per unit of channel
(`channel::unpack_scale`) rather than a bare 40 — the five-tap
coefficients sum to zero, so the packed floor cancels exactly and only
the gain survives into the outline.

### The reconstruction guard is a bias plus a tolerance

`hearing_post` rebuilds the visible surface from B and asks the wall
table about it, and the old error model — half a quantum, absorbed by
`sight::RECT_SHRINK` — was refuted by the same probe that measured the
floor. A slowly varying bias moves every value together without costing a
step of RESOLUTION, and `tap_error_probe` reads in-band values coming
back up to **+0.88 codes HIGH** — +62 mm at the shipped range, past the
50 mm shrink — with a worst absolute in-band error of about 1.6 nominal
codes. An endpoint placed at the raw reading landed INSIDE the wall its
surface stands against, the pixel read as a source seen THROUGH that
wall, and tapping a wall flared the fan behind it at 107% of the fan's
own image (`occlusion_probe` case 8). The repair is layered, and each
layer names its owner:

- **Every reconstructed wall-test endpoint goes through `probe_distance`**
  (`channel.rs`; the GLSL twin and its `DIST_RECON_BIAS` live in
  `pulse_pool.gdshaderinc`): the unpacked distance pulled one whole
  `quantum` — 0.0887 m — toward the eye. One quantum is the widest gap
  any measured driver showed, so no legal reading overshoots further and
  the biased probe can never pass the true surface, at ANY packing
  range — a guarantee `RECT_SHRINK` alone could not give at 40 m. An
  x-rayed source keeps its crossing: it stands metres past the wall that
  hides it, and the bias is under nine centimetres.
- **`sight::RECT_SHRINK` = 0.05** (`rust/src/sight.rs`) absorbs whatever
  error exceeds the bias: the occluder rect stops 0.05 m short of the
  wall's real face. It was 0.03 while distance was packed into the whole
  channel; each code is worth 81% more metres inside the band, so it rose
  with it. Its first purpose — a prop flush against a wall keeps an
  unblocked sight line — only ever asks occlusion to loosen, which is the
  same direction.
- **The composed guard is `channel::guard_codes`** — bias plus shrink at
  the band's own gain, **1.955 nominal codes** at the shipped range
  against the 1.6 measured — and `tap_error_probe` gates its live
  reading against the DERIVED number, never against a pasted ladder of
  literals that rots the moment either constant moves.

`channel::reconstruction_budget` survives as the conservative ceiling,
SUPERSEDED as the sole guard: it still refuses any `DIST_PACK_RANGE` at
or past `max_safe_range` — **45.12 m** at the shipped shrink, down from
49.10 when distance had the whole channel to live in — while
`level_plan::pack_range_budget` pulls the other way, telling a designer
to RAISE the range when the map outgrows it. The ceiling is still derived
from the half-gap model, so it refuses slightly too early now that the
probe subtracts a whole gap first; its rederivation against the biased
probe is issue #55, and until then a ceiling that refuses too early
refuses nothing that ships — 40.0 clears it by 5.12 m.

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
| standing image | `u_base` (material-wide; 0 for the world, 0.85 for the cane) | `u_source_volume` **and** `u_source_muffle` (**instance** uniforms, per source per frame), floored after packing by the material-wide `u_presence` |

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

### The source image is muffled as a whole, and it has a floor

`data_xray` composes its reveal as `muffle * max(wave, volume)`
(`source_image`; `rust/src/render/reveal.rs::source_image` is the
cargo-pinned reference), and the ORDER is the law. The two halves used to
arrive pre-multiplied into one number and enter as a floor under
`reveal_at` — and a floor only ever competes, so it lost: a source's hub
is unwalled from its own body by construction, `reveal_at` reads near 1.0
there however many walls stand between the source and the player, and
`max()` handed the 1.0 straight through. The documented
`0.30 / 0.09 / 0.027` muffle ladder held only while the source happened
to be silent. Kept apart — `u_source_volume` and `u_source_muffle`,
instance uniforms, per source per frame from the level's `tick_sources` —
the muffle multiplies the WHOLE image, which is the one thing a wall must
be able to do: take something away.

And then the floor, AFTER `pack_data`: `ALBEDO.r = max(ALBEDO.r,
u_presence)`, with `PRESENCE = 2 x GRAIN_AMP` = 0.068
(`rust/src/render/reveal.rs`, derived against
`rust/src/render/grain.rs::GRAIN_AMP`). Settled law 1 — a sound source is
always visible, as itself — was arithmetically false: three walls put the
image at 0.027, the vignette takes 55% of that at the screen edge, and
the film grain swings 0.017 either way, so the source was quieter than
the noise it was drawn in. At the vignette's floor a source now reads
0.0306 against a 0.0170 swing, a factor of 1.8, while staying far below
anything that would light a room. After `pack_data`, never inside it,
because `pack_data` multiplies by a camera-distance haze
(`exp(-0.05 * vd)`) that has nothing to do with hearing and would eat the
floor at exactly the ranges where the law was already failing.

### Which layer is this pixel? Two questions, not one

The hearing pass needs two different facts about the surface at a pixel,
and conflating them was a bug this pass shipped for exactly one commit:

- **`seen_walled`** — does something stand BETWEEN THE EYE AND the
  surface? Only the wall table can answer: at an x-rayed pixel the depth
  buffer holds the SOURCE's faked always-on-top value, not the
  occluder's, so a depth read knows nothing about what is in front. The
  ring cut and the detail gate run on this one.
- **`seen_image`** — is the surface an acoustic image at all? Here the
  depth read is exact and the wall table is only a proxy:

```glsl
bool depth_is_acoustic_image(float depth) {
    return depth >= ALWAYS_ON_TOP - SOURCE_BAND;
}
```

The source skin is opaque and writes its `DEPTH` inside the always-on-top
band, so a fragment landing in that band IS a source — no table, no
reconstruction, no inference. The outline cap runs on this one, and it is
where the depth read earns its place: the wall table misses a source
hidden behind a solid the admission rule refused. That table admits by
GEOMETRY, never by node class — anything standing floor to ceiling within
`SPAN_EPS` and at least `2 x WALL_T` across
(`level_plan::spans_the_corridor`), so seven of level_01's pillars are in
`u_walls` and its crates, barrels and standpipes are not — and a source
behind a refused solid used to borrow that solid's brightness.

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

The depth test is **ORed** with the wall-table inference rather than
replacing it. Both shipped targets are now measured and agree the texture
is live — desktop GL by `depth_texture_probe`, the browser by
`tools/measure_web_platform.sh` under SwiftShader and under ANGLE on
Apple Metal — but three drivers are not every driver: on one that returns
nothing the term is false everywhere and the pass degrades to precisely
its former behaviour. Better where measured, never worse anywhere.

One gap is closed and one is stated so nobody rediscovers it: the prop
gap is closed for the outline cap and OPEN for the ring cut. A player's
ring still washes over a source hidden behind a NON-SPANNING solid,
because that needs to know something stands in FRONT of the source and
neither surface can say so — the depth buffer holds the source's own
faked value there, and only spanning solids reach `u_walls`.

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
flare  = pulse_flare(ga, tail)   ← decay × closing window, already in [0, 1]
bound  = flare * atten * cone * gain * peak
if (bound <= reveal) continue;                          ← EXACT early-out
reveal = max(reveal, bound * source_reveal_vis(source, world))
```

**A wave ends, and it ends by CLOSING.** Until 2026-08-18 the loop had no
end condition at all: `dist > min(radius, max_r)` freezes into the static
`dist > max_r` once a front has run its course, and the decay
(`1.3·e^(-t/0.25) + 0.5·e^(-t/3)`, `rust/src/render/reveal.rs`) is a sum
of exponentials, so every point a wave ever swept kept **0.068** of peak
(a tap) or 0.257 (a hum) until some later, unrelated sound happened to
reuse its pool slot — the visible life of a sound was a property of the
slot allocator. The death gate now fires at exactly the tail
`PulsePool::emit` budgeted the slot for — **6 s for a tap, 3.5 for an
echo, 2.5 for a footstep, 2 for a hum**
(`rust/src/pulse_pool.rs::fade_tail`) — and costs one subtract and one
compare, ahead of the cone test and the exponentials.

How the envelope reaches zero matters as much as that it does, and
`reveal.rs` records the three candidates. CUTTING the raw decay off at
the tail trades an unbounded lifetime for a visible step — the 0.068 and
0.257 above. SHIFTING it down by its own value at the tail lands on zero
but darkens the WHOLE curve by a kind-dependent amount — 17.3 to 65.6
codes of 255 across the four kinds — so a cane tap and its own echo
striking one surface would read differently at the same age for no reason
but their slot budgets. What ships is a **closing window**
(`reveal::flare`): the decay is the ACOUSTIC law and the tail is the SLOT
BUDGET, so the budget is allowed to end the wave and nothing more. The
shape is untouched for the first `1 - CLOSE_FRACTION` — three quarters —
of every wave's life, then a smoothstep carries it to exactly zero at the
tail, identically for every kind.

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
lap  = |c_l.b + c_r.b + c_u.b + c_d.b - 4*c_c.b| * DIST_UNPACK_SCALE  // SHAPE, in METRES
nrm  = |c_l.g - c_r.g| + |c_u.g - c_d.g|          // DETAIL: per-face LABEL difference
sil    = smoothstep(u_sil_knee.x,    u_sil_knee.y,    lap)
crease = smoothstep(u_crease_knee.x, u_crease_knee.y, nrm)
reveal = max over the five taps of R     ← then capped by the x-ray clamp below
detail = seen_walled ? smoothstep(u_detail_knee.x, u_detail_knee.y, reveal) : 1.0
col    = vec3(max(sil * reveal, crease * detail * reveal))
```

SHAPE and DETAIL are two different facts and get two different laws. They
were fused here — one `max()`, one shared reveal — and the whole
perception model was inside the distinction that fusing threw away: where
a surface STOPS carries to a wave's full reach, while what a walled-off
source IS resolves only while its image arrives loud
(`rust/src/render/detail.rs` carries the derivation and the theorem).
With `detail == 1` — every world fragment — the composition is
bit-for-bit the fused line it replaces, and the fused
`edge = max(sil, crease)` survives for exactly one job: deciding where
the x-ray cap below runs.

**`filter_nearest` on `screen_tex` is load-bearing, not decorative.** The
data pass writes flat per-face labels with a hard step at every real seam.
A bilinear tap landing at an unlucky sub-pixel phase would blend two
neighbouring labels together, halving a genuine `MIN_SEP` (0.08) diff onto
a value the crease knee never crosses — the seam the
label law exists to draw would vanish exactly where a wave revealed it.
Never remove it; `shader_contract_test.gd` pins the declaration as source
text.

### Three knees, three owners

Every `smoothstep` above fades over a knee that is a validated Rust type
pushed by the composition root, never a GLSL literal. All three wrap
`render::knee::Knee`, which refuses an equal or inverted pair at
construction (the crease knee below carries the full reasoning), and
every shader default is deliberately NOT the shipped pair and fails DIM,
so a post material nobody pushed is loudly wrong rather than accidentally
right.

| knee | shipped | units | derivation | owner |
|---|---|---|---|---|
| `u_sil_knee` (SHAPE) | (0.48, 1.2) | metres of depth step | authored: the retired GLSL literals `0.012 / 0.03` × the 40 m range they were tuned against | `rust/src/render/silhouette.rs` |
| `u_crease_knee` (SEAMS) | (0.04, 0.08) | label difference | `(MIN_SEP/2, MIN_SEP)` — the separation the allocator hands out | `rust/src/render/crease.rs` |
| `u_detail_knee` (IDENTITY) | (0.30, 0.60) | reveal | `(SOURCE_THROUGH, SOURCE_THROUGH / LOW_KNEE_RATIO)` — the wall factor that already ships | `rust/src/render/detail.rs` |

**The silhouette knee is in METRES**, and that is the point of its
existence: the old literals were in channel units, which made the outline
a hidden function of `DIST_PACK_RANGE` — and
`level_plan::pack_range_budget` exists to tell a designer to raise that
range when the map outgrows it. Following that advice from 40 m to 60 m
would have taken a 0.8 m step from drawing at 42% to drawing at 1.6%, and
nothing anywhere would have said so. The pair is AUTHORED and says so in
`silhouette.rs`: no acoustic law derives how large a break a blind hero's
ear resolves — there is no frequency axis in this codebase — so the
numbers are the shipped look restated in units that do not move,
`0.012 x 40` and `0.03 x 40`.

**The detail knee is scoped to `seen_walled` fragments only** — the
wall-table verdict on the eye's own sight line, exactly and only the
x-rayed sources — and two playtests narrowed it there;
`rust/src/render/detail.rs` tells the story. Gating EVERY crease in the
game shipped first, and a playtest rejected it in one sentence per
symptom: a footstep's reveal peaks at 0.330 one metre out — under the
knee's own 0.30 floor — so a walking hero swept a room whose corners,
floor seams and face edges never drew. The second cut gated everything
the depth buffer calls an acoustic image, and a screenshot rejected that
too: an UNWALLED source is an image, so a quiet radio in the open drew
its chassis and antenna only inside a passing wave's wash and tore at the
0.30 reveal contour, the tear's boundary tracking the wave's own rim. An
unwalled source's muffle is 1 and needs no gating; the world is never
walled at all (a wall would hide it).

The knee opens at `SOURCE_THROUGH` = 0.3 (`rust/src/level_plan.rs`),
which is the ceiling on a once-walled source's reveal —
`muffle · max(wave, volume)` with both factors at most 1 cannot exceed it
through one wall — so the composition is a theorem rather than a tuning:
**a source behind a wall cannot draw a crease**, for any wave, for any
volume. You always know it is sounding in there; you stop knowing it is a
radio (`detail.rs::the_first_wall_takes_a_sources_identity`). And the
gate reads the FINAL reveal, after the x-ray cap has had its say, or a
source's creases would survive precisely because it was being dimmed for
standing behind a wall.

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
now half reconciled: `tap_error_probe` has re-measured the desktop LDR
path, and it does crush — everything written at or under 0.0274 comes
back exactly zero on Mesa/AMD desktop GL, the ≈0.027 figure to the third
decimal (the annihilation `channel.rs` documents under `TRANSFER_FLOOR`)
— while the browser readback stays linear. So the crush is a fact of the
desktop path, not of the format, and the ≈0.027 figure is a one-driver
desktop measurement, not a platform fact. The band stands under both
models this page describes. (A third model, a decode-on-read that COMPRESSED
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
pixels the shader asks the same pair of questions at each of the five
taps — the exact depth test first, the wall-table inference as the
platform fallback behind it:

```glsl
depth_is_acoustic_image(depth at tap)
    || wall_any_crossing(cam, cam + rd * probe_distance(tap.b))
```

and, where any tap is an image, clamps the reveal to that tap's own dim
value. Both sides of the silhouette — the source's pixels *and* the wall
pixels touching it — are capped. Every reconstructed endpoint is the
BIASED `probe_distance`, never the raw reading: a reading a hair high
places a real wall's own surface inside its occluder rect, and the cap
then feeds the wall's bright reveal to the source's outline — the 107%
flare `occlusion_probe` case 8 caught before the bias existed.

This is why tapping the wall in front of a fan does not flare its outline.

### The shells
Per pulse, the shader ray-traces the sphere of radius `speed × age`
analytically (`disc = b² - (oc·oc - r²)`), takes both intersections, and:

- **two different laws cut a ring, and both are needed.** First the
  CAMERA's: the eye cannot see air that something stands in front of —
  ONE comparison, against a DISTANCE: `if (t >= air_d) { continue; }`.
  `air_d` folds every ender of the eye's view with a minimum: the visible
  surface (`scene_d`, deliberately unbiased — rings die at the surface
  itself, not nine centimetres in front of it) and, where `seen_walled`,
  the nearest wall the eye's ray enters (`wall_first_entry` scaled onto
  the biased probe segment; `rust/src/sight.rs::visible_air` is the
  cargo-pinned reference). **The cut is a distance, never a flag**, and
  the flag shipped as a visible defect: the old
  `t >= scene_d || seen_walled` OR was fragment-constant, so it killed
  EVERY root at the pixel, including rings physically nearer than the
  wall that set it — and because an x-rayed source's skin takes the pixel
  from the wall behind it, the flag held across the source's whole
  screen-space silhouette, punching a source-shaped HOLE in rings drawn
  in the hero's own air. A distance keeps the root that is nearer than
  everything, which is the whole point. (Until 2026-08-14 a source's own
  shell (`typ > 2.5`) instead passed the world muffled by `HUM_THROUGH`;
  the exemption and the constant are gone from every shader and every
  Rust module);
- then the WAVE's, after the cone rejection:
  `if (wall_blocked_from(u_ppos[i], hp)) { continue; }`, keyed to the
  pulse's own origin, the same predicate `data_core.gdshaderinc` asks of the
  surfaces that ring lights. `rust/src/sight.rs::blocked_from` is its
  cargo-pinned reference. **This is not redundant with the camera cut above, and
  removing it as per-fragment cost reintroduces the leak it closes.** The
  camera's law answers "can the eye see this air", which coincides with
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

`UnseeingGame` (`rust/src/nodes/game.rs`) is the composition root: it
owns the five materials and every push. `main.gd` is gone with the rest
of shipped GDScript; `wave_mats()` survives as a callable on the node.

```
wave_mats = [data_mat, source_mat, cane_mat, body_mat, post_mat]
  u_time, u_flick               ← every frame, all five
  u_count, u_ppos, u_pdat, u_pdir ← every frame, from the pulse pool
  u_walls, u_wall_y, u_wall_count ← once, from the level
  u_breath, u_grain_t           ← every frame, post only
  u_crease_knee, u_detail_knee, u_sil_knee, u_grain_amp ← once, post only
  u_presence                    ← once, source skin (a MATERIAL uniform)
  u_base                        ← once, cane only (0.85)
  u_source_volume, u_source_muffle  ← per SOURCE LIMB, from tick_sources
```

Two rungs carry history. `u_wall_top` is retired: the wall table carries
each wall's own world Y span in `u_wall_y`, pushed beside its rect,
because one global top swept every occluder `[0, WALL_H]` regardless of
where its wall actually stood — a wall lifted with the gizmo left a
phantom barrier in the open air beneath it and an unoccluded strip across
its raised top, and a level root lifted bodily put every occluder below
the map, the barrier law failing open in silence. `sight::Occluder` is
one value holding rect and span, because a table of rects beside a table
of tops is two things that can disagree.

And the knees, the presence floor and the grain amplitude are pushed from
the Rust constants that own them rather than mirrored as GLSL defaults —
`u_grain_amp` lived for months as a shader default whose Rust doc merely
claimed a push existed, in the one place the ordering matters, since
`reveal::PRESENCE` is derived FROM it.

`u_oid` is gone from this ladder — the label reaches G through the mesh's
own `CUSTOM0` vertex attribute now, baked once at derive time
(`render::paint`), never pushed as a per-frame or per-instance uniform at
all.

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
