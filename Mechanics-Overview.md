# Mechanics — Overview

**Read this before touching anything.** It is the map of the whole machine:
what exists, where it lives, and which rules are load-bearing. The four
pages it links to go one level deeper each. Together they are meant to
replace re-reading the codebase from scratch.

*Current as of the map's 28 × 28 rebuild and the sound-source abstraction
(2026-08-04). Constants quoted here are the shipped values; the file named
beside each one is the single source of truth if they ever disagree.*

---

## 1. The one idea

The hero is **blind**. Nothing on screen is ever "the world". The player
sees only two things:

1. **Thin white outlines** where a sound wave has recently swept geometry.
2. **The waves themselves** — expanding shells ray-traced in the air.

If nothing emits, nothing is visible. There are no textures, no fills, no
materials, no lights. The art direction *is* an asset budget of zero, which
is why the repo is source-only.

## 2. The two layers

| Layer | Where | What lives there |
|---|---|---|
| **Engine** (hidden) | `rust/` — one gdext GDExtension, crate `unseeing-core` | Every law: wave simulation, echo physics, player kinematics, viewmodel math, level derivation, superface label colouring, geometry generation |
| **Game** (visible) | `game/` — Godot 4.7 project | Editor-authored `.tscn` scenes, five shaders, and ~400 lines of thin typed GDScript |

The split is a hard rule (`CLAUDE.md`): a non-technical collaborator must be
able to build content in the Godot editor without ever meeting the
machinery. Rust exposes itself only as **registered node classes with
`#[export]` knobs**. GDScript never implements a law; it wires systems
together and carries values.

Inside `rust/` there is a second split that matters just as much:

- **Pure modules** (`rust/src/*.rs`) — no engine types beyond godot's
  glam-backed math builtins (`Vector3`, `Basis`, …). Testable under plain
  `cargo test` with no Godot runtime. This is where every law lives.
- **Boundary modules** (`rust/src/ffi.rs`, `rust/src/nodes/*.rs`) — the only
  places engine classes may appear. They carry values across and add no law.

**Determinism is construction, not luck**: no hashed iteration near an
output, no system time, no randomness outside seeded PCG32 streams. Desktop
and wasm must replay the same waves or neither is trustworthy.

## 3. File map

```
rust/src/
  lib.rs             module list + the layering law, stated
  ffi.rs             WaveCore — the pool/echo book behind the GDScript shim
                     (the ONE place `unsafe` is allowed: the gdext entry point)
  pulse_pool.rs      the 64 pulse slots, packing, eviction, lifetimes
  echo_queue.rs      scheduled reflections, fired when the wavefront arrives
  ray_fan.rs         golden-angle spherical sampling for reflections
  clustering.rs      merging ray hits per 0.9 m cell, deterministic order
  sight.rs           which walls a straight line pierces — the occlusion
                     reference the GLSL transliterates
  sound_source.rs    what a SOURCE is: the volume law, spread, cadence
  fan_wave.rs        the fan's motion curves + its shipped voice
  radio_wave.rs      the radio's shipped voice + the pinned loudness ladder
  viewmodel.rs       head-bob, sway, the cane's carry and strike, footsteps
  cat_body.rs        the companion cat's silhouette skeleton
  cat_brain.rs       the cat's seeded wanderer
  cat_gait.rs        the cat's four-beat walk
  level_plan.rs      derived level contracts: wall boxes, axis snapping,
                     centerlines, the dev demo tap
  prop_shape.rs      generated geometry (the wedge; boxes and cylinders are
                     engine primitives)
  oid_palette.rs     retired to two primitives (Box3, welsh_powell) the
                     render/ colouring below still borrows; the per-solid
                     id budget it used to own is gone
  render/            the rendering subsystem (2026-08-12): how the world is
                     SEEN, decoupled from object/placement logic
    faces.rs         a solid's world box/shape → its face set
    superface.rs      the merge law over faces — COPLANAR_EPS, PATCH_EPS
    labels.rs        the role table + graph colouring over superfaces —
                     MIN_SEP, the label budget
    paint.rs         bakes labels into CUSTOM0, deals skins/materials
  observe/           the debug observability layer: the state vector and the
    mod.rs           "why" re-computations, all pure and engine-free
    pool.rs          per-slot observation, decoded from the public lanes
    evict.rs         which slot the next sound would claim, and by which rule
    ray.rs           explain_ray — per-wall occlusion detail (see the caveat
                     on Debugging and Observability: it is NOT a shader oracle)
    oids.rs          explain_oids's two censuses: the per-face
                     coplanar_label_faults postcondition (a statement over
                     the class graph — it cannot fail; the bake is pinned
                     by the mesh-reading map tests) and the older
                     solid-granularity touch graph it sits beside
    reflect.rs       explain_reflection — the fan, accounted for ray by ray
  nodes/
    mod.rs           the registered classes, and why two are abstractions
    source.rs        trait SoundSource + SourceRig  (the source abstraction)
    solid.rs         trait WaveSolid + Skin + builders (the solid abstraction)
    level.rs         WaveLevel — the single injection point and derivation
    wall.rs          WaveWall (the only solid that occludes)
    props.rs         WaveProp / WaveColumn / WaveWedge
    fan.rs           SoundFan
    radio.rs         SoundRadio
    cat.rs           WaveCat
    hero.rs          HeroBody (viewmodel: arm, cane, legs)
    player.rs        UnseeingPlayer (movement, cane raycasts, footsteps)
    limbs.rs         shared limb-building helpers for creatures
    observer.rs      WaveObserver — the debug window, read-only by contract

game/
  scenes/main.tscn       one node: UnseeingMain
  scenes/level_01.tscn   THE MAP — editor-authored, the source of truth
  scripts/main.gd        the composition root: creates materials, injects,
                         owns the simulated clock and per-frame globals
  scripts/pulses.gd      Pulses — a thin shim over the Rust WaveCore
  scripts/flicker.gd     the nervous-light stream
  scripts/demo_tap.gd    the input-less dev tap
  shaders/
    pulse_pool.gdshaderinc  the pulse + wall-table PROTOCOL (shared)
    data_core.gdshaderinc   the shared fragment machinery of both data skins
    data_pass.gdshader      the WORLD skin (real depth)
    data_xray.gdshader      the ACOUSTIC IMAGE skin (always-on-top, sources)
    hearing_post.gdshader   the HEARING pass (everything the player sees)
  tests/                 23 gdUnit4 suites
```

## 4. The frame, end to end

`game/scripts/main.gd::_process` is the whole game loop:

1. `now += dt` — a **simulated** clock, never wall time (movie-maker runs
   and time scaling must stay correct).
2. `player.tick(now)` — movement, cane, footsteps → waves into the pool.
3. Push `u_time` and `u_flick` to all five wave materials.
4. `level.tick_sources(now, camera_position)` — advance every sound source's
   clockwork and dim each one's standing image by the walls between the eye
   and *that* source's hub.
5. `cat.tick(now)` for each companion.
6. `pulses.apply(now, wave_mats)` — fire due echoes, then push the 64-slot
   pool into every material as uniform arrays.
7. `hero.update(now, dt)` — rebuild the viewmodel mesh for this pose.

Then the renderer runs two passes ([Rendering](Mechanics-Rendering)):
the **data pass** writes reveal/label/distance into colour channels, and
the **hearing pass** turns that into outlines and shells.

## 5. The five laws that break everything if violated

1. **Waves only.** Nothing is visible that a wave has not swept, except a
   standing source image and the hero's own cane. If you add a light, a
   fill, or a texture, you have left the genre.
2. **One silhouette per object; where two solids overlap they are outlined
   together.** Flush, continuing surfaces melt into one silhouette — merged
   same-facing coplanar faces share one label bit-for-bit, by construction,
   not luck. Bends and steps still draw: a room corner, a shelf edge, a
   crate's pierce line into a wall. Two SEPARATE touching solids still need
   labels ≥ 0.08 apart. Creatures and sound sources never merge with the
   world. The merge law lives in `rust/src/render/superface.rs`, the label
   budget in `rust/src/render/labels.rs` — see
   [Level and Objects](Mechanics-Level-and-Objects) and
   [Rendering](Mechanics-Rendering).
3. **The always-on-top hack is a FRAGMENT depth write**, never a vertex
   `POSITION` override. Faking clip-space z defeats near-plane clipping, and
   geometry crossing the camera plane rasterises as full-screen projective
   sheets that stamp garbage over the whole data buffer.
   (`data_core.gdshaderinc`, `ALWAYS_ON_TOP = 0.999999`.)
4. **One Rust GDExtension per wasm export.** Every native system joins the
   single crate. This is a gdext/web limitation, not a preference.
5. **No `unsafe` Rust.** The crate is `#![deny(unsafe_code)]`; the single
   permitted exception is the `unsafe impl ExtensionLibrary` entry point in
   `ffi.rs`.

## 6. Where to go next

- **[Rendering](Mechanics-Rendering)** — the two passes, the channel
  protocol, the outline maths, the acoustic image, the mood layer.
- **[Waves](Mechanics-Waves)** — the pulse pool contract, pulse kinds,
  reflections, and the analytic wall occlusion shared by CPU and GLSL.
- **[Sound Sources](Mechanics-Sound-Sources)** — the abstraction, the volume
  law, the fan and the radio, and how to add a third.
- **[Level and Objects](Mechanics-Level-and-Objects)** — authoring the map,
  the four solid shapes, derivation, and the role/label budget.
- **[Build, Test, Deploy](Engineering-Build-Test-Deploy)** — toolchains,
  pins, the gate, the deploy pipeline, and the traps that have cost real
  time.
- **[Debugging and Observability](Engineering-Debugging-and-Observability)**
  — how to ask the engine what it is doing instead of taking a picture of
  it: `WaveObserver`, the four verbs, the refusal contract, and — read this
  part before you trust an answer — the one question the layer *cannot*
  answer, because nothing in this repo asserts that the shaders are correct.
