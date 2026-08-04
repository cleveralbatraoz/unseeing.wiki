# Mechanics — Rendering

Two passes. The first never draws anything a human would recognise; it
writes **data** into colour channels. The second reads that data off the
screen texture and produces every pixel the player ever sees.

Sources of truth: `game/shaders/pulse_pool.gdshaderinc` (the shared
protocol), `data_core.gdshaderinc` (shared fragment machinery),
`data_pass.gdshader` (world), `data_xray.gdshader` (sources),
`hearing_post.gdshader` (the hearing pass), `game/scripts/main.gd` (wiring).

---

## 1. The channel protocol

Every data-writing skin packs the same three numbers (`pack_data` in
`data_core.gdshaderinc`):

| channel | contents |
|---|---|
| **R** | **reveal** — how recently and strongly a wave swept this point, modulated by the nervous-light flicker and faded with camera distance |
| **G** | **object id** — the flat per-instance `u_oid` when the level assigned one, else a normal-derived value `0.5 + n.x*0.30 + n.y*0.17 + n.z*0.09` |
| **B** | **camera distance** / `DIST_PACK_RANGE` (40 m), clamped |

Distance is packed on purpose rather than read from the depth texture: the
depth texture is unreliable on WebGL2/Compatibility, and the web build is a
first-class target.

## 2. The two skins

Both skins `#include "res://shaders/data_core.gdshaderinc"` and share the
reveal loop, the object id, and the wall table. They differ in exactly three
things.

| | `data_pass` (WORLD) | `data_xray` (ACOUSTIC IMAGE) |
|---|---|---|
| worn by | walls, props, slabs, the cat, the hero's body and cane | every sound source |
| render mode | `cull_disabled` | **`cull_back`** (mandatory — under an always-pass depth test a mesh's own back faces would stomp its front faces in draw order) |
| depth | real write + test | `DEPTH = source_depth(distance)` — inside the always-on-top BAND |
| standing floor | `u_base` (material-wide; 0 for the world, 0.85 for the cane) | `u_source_floor` (**instance** uniform, per source per frame) |

`v_world` and `v_nworld` stay **true** world values even while the
rasterised depth is faked, so the distance in B and the normals in G never
lie.

### The perceptual ladder is draw order
Both skins stay in the **opaque** pass (only opaque surfaces reach the
screen texture the hearing pass reads), where the sort key is
`render_priority` first. The world sits at priority 0, sources at 20, so
once a source fakes its depth to always-pass, draw order lays its acoustic
image over the world.

### The acoustic-image layer is a BAND, not a sheet
A *constant* always-on-top depth only works while the world holds one
source. Two images writing the same value resolve against each other by
opaque draw order alone, and Godot sorts opaque surfaces near-to-far — so
the **nearer** source draws first and the farther one, passing `GEQUAL` on
an equal value, paints over it. So:

```glsl
const float SOURCE_BAND = 1.0e-5;
float source_depth(float dist) {
    return ALWAYS_ON_TOP - SOURCE_BAND * clamp(dist / DIST_PACK_RANGE, 0.0, 1.0);
}
```

Every source still beats every world fragment — a world surface would have
to be inside the near plane to reach the band — while sources, and a single
source's own overlapping limbs, resolve by true distance.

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
cone gate:     skip if outside a directed wash's cone   ← cheap, comes FIRST
attenuation:   1 / (1 + dist² * 0.06)
flare:         1.3·exp(-ga/0.25) + 0.5·exp(-ga/3.0),  ga = age - dist/speed
bound  = min(flare,1) * atten * cone * gain * peak
if (bound <= reveal) continue;                          ← EXACT early-out
reveal = max(reveal, bound * source_reveal_vis(kind, source, world))
```

**The early-out is exact, and it is the loop's affordability.** The
accumulator is a `max` and `source_reveal_vis` only ever returns a value in
[0, 1], so `bound` — computed with that factor at its maximum — is an upper
bound on the pulse's contribution. A pulse that cannot beat what is already
accumulated is dropped *before* the per-fragment wall walk. No pixel
differs; only the cost. It matters most for an **even** source, whose
sphere passes the cone gate in every direction.

`source_reveal_vis` is where the wall law lives:

- a player-made sound (kinds 0, 1, 2) is **cut crisp** at a wall — including
  echoes, because a reflection is stopped by a wall like any sound; the
  reflection ray only decides where the echo is *born*;
- a world source (kind 3) is **muffled**, `HUM_THROUGH^walls`, so a far
  surface dims instead of turning black against a ring still travelling
  through the wall.

The wall count uses `crossings_from`, which skips the wall the source is
born inside — so a tap struck flush on a wall still lights that wall's own
near face.

**The cone gate is placed before the wall loop deliberately.** It spares a
directed source's narrow sweep the per-fragment occlusion work over most of
the screen. Omnidirectional sounds (every hero sound, and the radio) pay the
loop wherever their radius reaches, which is correct — those *are* cut or
muffled at walls.

## 4. The hearing pass

A fullscreen quad glued to the camera (`extra_cull_margin = 16384` so Godot
does not frustum-cull the tiny quad it thinks it has). Its vertex shader
pins `POSITION` to the whole screen, ignoring the quad's 3D placement.

Everything the player sees comes from two ingredients plus a mood layer.

### Outlines
Five taps of the screen texture (centre + 4 neighbours):

```glsl
lap  = |c_l.b + c_r.b + c_u.b + c_d.b - 4*c_c.b|   // SILHOUETTES: distance Laplacian
nrm  = |c_l.g - c_r.g| + |c_u.g - c_d.g|           // CREASES: object-id difference
edge = max(smoothstep(0.012, 0.03, lap),
           smoothstep(0.04,  0.08, nrm))
reveal = max over the five taps of R
col    = vec3(edge * reveal)
```

**This is the seam law in one line.** Where two objects *interpenetrate*
there is no depth step, so `lap` has nothing to bite on and the id
difference in G is the *only* thing that can draw their seam. Two touching
objects with ids closer than 0.08 draw a weak seam; identical ids draw
none at all and the pair melts into one shape.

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

- a **player** ring dies at the world (`t >= scene_d`) and never washes an
  x-rayed source seen through a wall;
- a **source** wave passes the world muffled by `HUM_THROUGH`;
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
  u_source_floor                ← per SOURCE LIMB, from WaveLevel::tick_sources
  u_oid                         ← per instance, once, from the level's colouring
```

Membership in `wave_mats` is literally what makes a skin see the waves.
`wiring_test.gd` pins the ladder, the priorities and the skin identities.

## 6. Adding a skin

If you need a new data-writing skin: include `data_core.gdshaderinc`, set
`v_world`/`v_nworld` in the vertex stage, pick your standing floor, and add
the material to `wave_mats`. Do not re-implement the reveal loop, do not
reimplement the depth hack (it lives once, in the core, and the test asserts
no other file contains `0.999999` or `POSITION =`).
