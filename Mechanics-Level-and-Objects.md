# Mechanics — Level and Objects

The map is **editor-authored data**, not code: `game/scenes/level_01.tscn`
is the source of truth and any node in it may be dragged. Everything the
engine needs — wall centerlines, the spawn, the dev tap, the occluder table,
the object ids — is *derived* from the nodes as they stand, so a designer
who moves a wall has moved the contracts with it.

Sources of truth: `rust/src/nodes/level.rs` (derivation and injection),
`rust/src/nodes/solid.rs` (the abstraction), `rust/src/nodes/wall.rs`,
`rust/src/nodes/props.rs`, `rust/src/level_plan.rs` (the pure math),
`rust/src/prop_shape.rs` (generated geometry),
`rust/src/render/{faces,superface,labels,paint}.rs` (**the role/label
budget** — the rendering subsystem that replaced the object-id budget,
2026-08-12), `game/tests/map_test.gd` (the shipped map's invariants).

---

## 1. The four solids

All four reach the level through **one** door, `trait WaveSolid`:
`set_material`. The level collects them with
`Gd::try_dynify::<dyn WaveSolid>()` and names none of them. A fifth shape is
a new file plus one `mod` line.

**The trait shrank on 2026-08-12.** It used to also carry `set_oid`/`oid`
— the per-instance flat id the old colouring painted every solid with. The
superface campaign's derive-time paint pass (`render::paint`) replaced that
with a real per-face label baked straight into each mesh's `CUSTOM0`
channel, read back off the mesh itself; no solid needs to speak for its own
id through this trait any more, and every solid's own `#[func] oid()`
(where one exists, for debug reads) goes straight to its `Skin` instead.

| class | shape | origin | occludes? | knobs |
|---|---|---|---|---|
| `WaveWall` | box, floor to ceiling | node stands at the centerline midpoint, on the floor | **yes** | `length` |
| `WaveProp` | box | **centred** on the node | no | `size` |
| `WaveColumn` | cylinder | **stands** on the node | no | `radius`, `height` |
| `WaveWedge` | triangular prism | **stands** on the node | no | `size` |

**Why three prop shapes.** In a contours-only world an object *is* its
silhouette. A box draws corners; a cylinder draws a curve; a wedge draws a
diagonal. A room furnished from only one of them reads flat.

**Why the origin law differs.** A box is as often floating (a shelf, a
tabletop, a beam) as standing, so it is centred. A barrel or a ramp that is
not resting on something is a mistake, so `y = 0` puts them on the floor and
the common case needs no arithmetic from the designer.

**Standing is a law about the FLOOR, so it is read in world space.** A
column and a wedge put their **lowest point in WORLD space at the node's own
y**, under whatever turn their own transform and their ancestors' put on
them. Upright that is half the height (every shipped column and wedge, byte
for byte unchanged); laid on its side a barrel rests on its **radius**. The
lift is a *local* offset, so a "half the height along local +Y" would point
sideways the moment the node tipped — measured, a default barrel at
`rotation.z = π/2` sank to `y = −0.300` and a wedge to `−0.600`. The
arithmetic is pure and cargo-held: `prop_shape::cylinder_lift` /
`wedge_lift`, built on the *support* of the shape along the basis's second
ROW (exact under scale and shear, not a bounding-box estimate), inverted
back through the basis by `standing_lift` — which checks the determinant
first, because `Basis::inverse` hits a `glam_assert` on a singular matrix.
The lift is re-read on `NOTIFICATION_TRANSFORM_CHANGED`, not only when a
knob moves: turning a node in the viewport fires no setter, and the editor
would otherwise show the shape sinking until the scene was reloaded.

### The size knobs never lie
One law across all four shapes, so the Inspector reading is the geometry:

- **A negative knob folds to its magnitude** (`solid::SignFold`). A mesh
  takes a negative extent and draws its mirror; `BoxShape3D` /
  `CylinderShape3D` **refuse** it and silently keep the size they had — the
  default 1 m cube on a fresh node — so the drawn shape and the struck shape
  stop being the same object, and the engine's only diagnostic names no
  node. `level_plan::wall_box` / `wall_segment` take `.abs()` too: a
  negative length also swept the centerline backwards.
- **The node's SCALE is folded into the knob on `_ready`, and the node comes
  back at 1.** A `WaveProp` of `0.5` under `scale (4, 1, 2)` used to draw,
  collide and colour as `2.0 × 0.5 × 1.0` while the Inspector reported
  `0.5`. The box and the wedge take a scale exactly (`fold_box_scale` —
  three components into three, along the same local axes the geometry is
  built on). A **column cannot**: one radius against three components, so
  `fold_column_scale` takes the axial part exactly and the **larger** of X
  and Z across the cross-section, warning that an elliptic cylinder is not
  in this vocabulary — outward, so the shape *contains* what was drawn.
  Magnitudes only: a mirrored axis is a reflection, and no size expresses
  one. The fold is local scale, `_ready` only (never on a transform change,
  where it would fight the editor's scale gizmo mid-drag), and it does not
  fire on the float dust a decomposed rotation leaves behind.

Where a wall **discards** its scale, a prop **absorbs** it — a wall's length
feeds an occluding centerline and is physics, a prop's extent is free. Both
leave the S key meaning nothing, and both warn naming the node.

- **A resize keeps the labels the derive already baked.** Under the old
  protocol the id lived in a per-instance uniform and survived a rebuilt
  mesh for free; the label lives IN the mesh now (`CUSTOM0`), and every
  resize path rewrites that surface. So `render::paint::resize_box_surface`
  and `resize_triangle_surface_preserving_labels` carry the existing
  `CUSTOM0` across instead of rewriting it with the builder's placeholder
  ordinals — positionally, which is sound because every resize here is
  shape-preserving in its vertex list (a box is always `FACE_ORDER`'s six
  quads = 24 vertices, a column always `COLUMN_SEGMENTS × 12`, a wedge
  always its eight triangles: the knobs move where vertices are, never how
  many).

  **The carry is scoped to static solids, and the scoping is the point.**
  The triangle path has TWO entry points: the preserving one above, whose
  only callers are the column and the wedge, and a plain
  `resize_triangle_surface` that writes the caller's labels straight
  through. Everything rebuilt per frame — the hero's cane and body, the
  cat's whole mesh — and every sound-source limb takes the plain one. They
  choose their own (constant `role_label`) label every call, so there is
  nothing to carry; carrying would cost a full `surface_get_arrays` engine
  round trip per frame over ~8.8k vertices, and would silently freeze the
  first build's labels the day one of them varied its label at runtime,
  since their tessellations are fixed-resolution and the length always
  matches. Without it a knob dragged
  after `_ready` handed the shader raw `1.0 … 5.0` where a label belongs,
  creasing every internal face boundary. It carries the labels; it does
  **not** re-derive them — the superface partition is a level-wide
  decision taken once, and a solid resized afterwards may genuinely belong
  in a different cluster.
- **A degenerate solid is refused by name, and left alone.** A box with a
  zero extent folds four of its six faces away (`face_from_poly` refuses a
  collapsed polygon) and a column with a zero radius has no rim area at
  all (`column_faces` refuses it the same way). Either way the solid
  contributes fewer faces than `render::paint::face_count` promises
  ordinals for, so `WaveLevel::paint_labels` refuses that ONE solid out
  loud, naming it, and skips its bake entirely — the mesh keeps the
  placeholder ordinals its builder wrote rather than being flattened to
  `0.0`, and every healthy solid in the same derive still paints.

### The wall is the only special one
A wall **occludes**, so its geometry is physics. The axis law is enforced in
`_ready`, in **world space**: whatever rotation reaches the node — its own or
an ancestor's — snaps to the nearest quarter turn, built from
`level_plan::quadrant_basis`'s exact 0/±1 columns (no trig dust for the
rasteriser), and written back with `set_global_transform`. A quadrant basis
has unit columns, so that annihilates inherited scale with the same stroke —
`length` is the one size knob however deep a prefab nests the wall.
`segment()` re-derives its quadrant from the same global transform it takes
the origin from, so the occluder and the drawn box are one placement read
once. The snap warns when it actually moved something, so the designer
learns the law instead of fighting ghosts.

A wall's box is its centerline padded by `WALL_T = 0.15` each way, `WALL_H =
3.0` tall. Two walls whose centerlines meet therefore share a clean corner.

**A doorway is a gap between two wall segments sharing a centerline**, never
a hole in one wall — a `WaveWall` is a solid box.

### The wedge is generated
Godot ships neither a triangular-prism mesh nor collider.
`prop_shape::wedge_triangles` emits 8 triangles / 24 vertices with
**explicit normals** (normals are the crease id for anything the level has
not painted, so a smeared normal draws a smeared edge), and
`wedge_hull` gives 6 points for a `ConvexPolygonShape3D`. Winding is not
load-bearing — the world skin renders `cull_disabled`.

Trap: the hull must be **filled before the shape is attached**. A
`ConvexPolygonShape3D` with no points logs `Failed to build convex hull` the
instant a collider is given one.

## 2. What the level derives

`WaveLevel::_ready` (skipped in the editor, which wants shapes to drag, not
contracts):

1. **Slabs** — floor and ceiling from the `extents` knob; the floor's top
   exactly at `y = 0`, the ceiling's underside exactly at `WALL_H`.
2. **Wall centerlines** — `(x1, z1, x2, z2)` per wall, from its position,
   `length` and snapped quadrant.
3. **The occluder table** — each centerline inflated by `sight::wall_rect`
   and pushed as `u_walls` / `u_wall_count` / `u_wall_top` to both data
   skins; `wall_rects()` hands the same table to the hearing pass.
   Truncated at `MAXW = 32` **loudly**.
4. **Labels** — every painted solid's faces, merged into superfaces and
   coloured against the role table, then baked into each mesh's `CUSTOM0`
   (below): `faces → superfaces → labels → paint`, one derive-time pass
   run from `paint_labels()` after the census above it.
5. **The spawn** — a `Marker3D` child named `SpawnPoint`, standing on the
   floor, facing where the hero should look; lifted by `SPAWN_LIFT = 0.9`
   to capsule height. Missing ⇒ loud error, level origin as fallback.
6. **The dev demo tap** — a point on the face of the wall between the spawn
   and the **first sound source** in scene order, for input-less runs
   (`UNSEEING_DEMO=1`, or `?demo` in the web URL). `ZERO` when they share a
   room or the level is silent.

### Injection
`inject(data_mat, source_mat, pulses)` is called **before** the level enters
the tree, because children run `_ready` first and a source refuses to build
uninjected. The level then deals: the world skin to every solid, the cat and
the slabs; the acoustic-image skin plus the pool to every source; the pool
plus the world skin to the cat. **A designer never assigns any of this** —
dropping a node under the level is enough.

#### Scene composition is transparent to derivation

`WaveLevel` discovers the live scene recursively in deterministic depth-first
scene order. A plain `Node3D` contributes no gameplay entity of its own, but it
is a transparent grouping boundary: typed descendants beneath it are still
collected. An ordinary nested `PackedScene` instance and a true inherited scene
need no runtime registration or flattening step. Their authored ancestor
transforms compose in world space before wall centerlines, collision,
occlusion, source and creature poses, prop shapes, and the spawn are derived.

The recursion is owned by `rust/src/nodes/level.rs::collect`. It recognizes
solids and sources through their existing dynamic contracts and recognizes
walls, runs, cats, and `WaveSpawn` through their existing registered types,
then recurses beneath every child whether that child was recognized or not.
This is scene composition through the existing census, not a new inheritance-
aware runtime abstraction.

A `WaveRun` is authored, but the `RunSeg1` wall it builds is derived live data.
`rust/src/nodes/run.rs::WaveRun::rebuild` creates the segment without a scene
owner. The recursive census still consumes that live `WaveWall` in the wall,
solid, paint, collision, and occlusion results even though the saved
`SceneState` correctly contains no `RunSeg1`.

Occlusion remains a geometry verdict, never a node-class verdict:
`rust/src/level_plan.rs::spans_the_corridor` admits a solid only when it spans
floor to ceiling within `SPAN_EPS` and its minimum horizontal extent is at
least `2 * WALL_T`; refused props still contribute authored source-image
clarity through `level_plan::prop_through`. Scene nesting does not change that
law.

## 3. THE ROLE / LABEL BUDGET

**This section describes the law the 2026-08-12 superface campaign
replaced the object-id budget with.** The G channel is still one number in
`[0.15, 0.96]` (the sRGB-safe band; a value below ≈0.027 crushes to zero on
the round trip, so 0.15 keeps real margin — with the one grandfathered
`Case` exception below) and every FACE has to fit in it
— the unit changed from *object* to *face*, which is the whole reason a
wall corner can draw a crease while its own flush cap melts into the next
wall.

At derive, every painted solid contributes its **faces** — the planar ones
`render::faces` emits: a box 6, a wedge 5, a slab 6, and a column **2**,
its two flat rims. A column's curved side has no plane at all, so
`render::faces` emits nothing for it: it never enters the face census and
can never be a merge candidate, which is exactly the property the merge
law leans on. The *3* a column's mesh carries in CUSTOM0 is
`render::paint::face_count`'s ordinal count, not a face count — the flank
still needs its own ordinal so it never shares a vertex with a rim.
`render::superface::superfaces` decides which faces share one label:

- **Merge**: same axis, same outward-facing direction (min-with-min or
  max-with-max), planes coplanar within `COPLANAR_EPS` (`2e-3`) with
  tangent-rectangle overlap past `PATCH_EPS` (`1e-3`). All faces in one
  superface get ONE label — bit-identical, so the two writers of any
  fighting pixel agree by construction.
- **Everything else that touches** — faces sharing a mesh edge within a
  cluster, visible face pairs of touching solids across cluster members,
  anything crossing a cluster boundary — takes a label at least `MIN_SEP`
  = 0.08 away (`render/labels.rs`).
- **A solid that overlaps nothing is a SINGLETON**: its faces collapse to
  ONE class regardless of rule (a) above, so a lone box, column or wedge
  costs exactly one label and draws exactly the pre-superface look — one
  silhouette, no interior lines. Without this collapse the shipped map
  starved outright (93 superfaces short of a 5-entry palette): rule (a)
  applied with no cluster scoping demanded six mutually-disjoint labels
  for any two ordinary touching solids, since a box's own face graph is
  3-chromatic per side.
- **A column's FLANK gets its class afterwards**, in
  `render::paint::add_flank_classes`, because the merge law above has no
  polygon to give it. Two branches: a SINGLETON column's flank *aliases*
  the class its own rims already collapsed to, so the barrel wears one
  uniform label rim to side; a column in a MULTI-MEMBER cluster gets a
  fresh class of its own, permanently separated from its own rims, from
  every touching solid's classes, and from any other column flank it
  touches. Without it a column standing flush on the floor would draw its
  rim's label straight onto its side.

`render::labels::Role`/`role_label` is the one fixed table every creature
and source's own limbs read at build time (`render/labels.rs`), replacing
the id constants that used to live scattered across `nodes/radio.rs`,
`nodes/fan.rs`, `nodes/cat.rs`, `nodes/hero.rs` and `nodes/level.rs`'s own
`OID_FLOOR`/`OID_CEIL`:

```
 label  role                                    who
 -----  --------------------------------------  ------------------------
 0.05   Case  — a source's CASE, the part that   the radio's chassis
        stands on world geometry
 0.15   Floor — the FLOOR slab
 0.33   Shell — a source's SHELL                 the fan's housing,
                                                  the radio's fascia
 0.63   Moving — a source's MOVING part          the fan's blades
 0.70   Cat — the companion cat
 0.82   HeroBody — the hero's legs and torso
 0.90   Ceiling — the CEILING slab
 0.96   HeroCane — the hero's arm and cane
```

`Case` (0.05) is grandfathered below the 0.15 comfort line — the radio
chassis's pre-existing value, unmoved by the campaign. It is safe where it
stands, and derived rather than assumed: every label a derive can hand out
clears `MIN_SEP` against it (`Floor` 0.15 by 0.10, its own `Shell` fascia
by 0.28, the whole world palette by 0.20 or more), and the web build's G
channel round-trips linearly enough that the 0.10 gap arrives as ≈0.094
and still saturates the crease. Placeholder ORDINALS do come closer —
ordinal 0 is `0.0` — but a mesh wears those only until a derive paints it,
which covers any unpainted mesh: in the editor, on a solid the derive
refused out loud, and on one added under the level after `_ready`, since
`derive` runs from `ready` alone and there is no re-derive hook.

`Case` is also the last of its kind: 0.10 is the smallest margin in this
table, and a second label down here would have nothing to separate from
`Case` against. Put new labels in the band. Every role class is an
**anchor**: excluded from the colouring entirely, its label given
directly, and every OTHER class it touches banned from any palette slot
within `MIN_SEP` of it — a wall touching a source is banned from the
slots near that source's role labels and takes another from the world
palette (`WORLD_OIDS`, `[0.25, 0.34, 0.43, 0.52, 0.61]`, `nodes/level.rs`,
unchanged from before the campaign), while walls elsewhere keep all five.
**Creatures and sources never merge with the world or each other**, and
the reason is census exclusion, not geometry: they never enter
`WaveLevel::paint_entries` at all, so no face of theirs is ever offered to
the merge law and no merge edge can form. Do not read the guarantee as
"their shapes are curved" — the radio's chassis and the fan's motor
housing and blades are plain six-flat-face boxes, and a boxy source pushed
flush against a wall would present exactly the same-facing coplanar
contact the merge law fuses, if it were ever asked. It is not asked. They
participate only as **anchors**, whose labels ban nearby palette slots for
whatever their swept box touches. Slabs are
anchors too — `Floor` at 0.15, `Ceiling` at 0.90 — because walls ABUT them
(opposite-facing contact, never a merge candidate), so the wall–floor and
wall–ceiling seams keep drawing exactly as before.

### The wall-merge warning
Walls are structural, so a prop's overlap joining it into a wall cluster is
more often an accident than intent — and unlike a prop-prop merge (silent,
see below), it names itself at derive: `render::paint::wall_merge_warnings`
walks every non-wall solid sharing a cluster with any wall and logs, by
name, that its faces now take the wall's labels and its pierce lines draw.
Prop–prop merges stay silent; only a wall cluster warns.

### MERGING_PROPS — the lawful, silent prop merges
Two prop-prop merges are real, verified, and deliberately unwarned:
`ShelfSideA`/`ShelfSideB` merging into `ShelfBack`, and `RackSideA`/
`RackSideB` merging into `RackBack` — two bookcase assemblies whose sides
are flush with their own backs by authored design, not an accident a
designer needs to hear about. `game/tests/map_test.gd`'s `MERGING_PROPS`
names those six solids as the ONLY non-wall solids on the shipped map
allowed to share a superface class with anything
(`test_only_the_named_props_melt_into_a_neighbour`); a seventh prop that
melted into a neighbour is a bug, not a feature. Walls are absent from the
list on purpose — the 17-wall network merging into one drawn structure is
the campaign's whole point, and a non-wall solid that joins a WALL cluster
is caught by the derive-time warning above rather than by this list.

### The colouring
`render::labels::assign(sf, anchors, palette)`:

- takes the superface graph `render::superface::superfaces` already built
  (classes plus `separations` — the pairs that must land `MIN_SEP` apart),
- excludes every anchored class (a role, a slab) and gives it its fixed
  label directly, banning every palette slot within `MIN_SEP` of it for
  every class it separates from,
- colours the remainder greedily in **Welsh–Powell order**
  (most-constrained class first, ties by class index) — borrowed, not
  forked, from `oid_palette::welsh_powell`, the same algorithm the retired
  per-solid colouring used — **deterministic**, which is the
  non-negotiable half: desktop and wasm must colour identically or they
  draw different worlds,
- never panics. A class it cannot satisfy takes the least-contended slot
  and the level reports `starved` loudly (`WaveLevel::paint_labels`) —
  `starved == 0` is pinned on the shipped map
  (`test_shipped_level_derives_with_no_starved_classes`).

The old per-solid machinery this replaced —
`oid_palette::assign`/`Fixed`/`Assignment` — is retired outright (no
caller left); `Box3`/`NO_OID`/`MIN_SEP`/`TOUCH_EPS`/`separated`/
`welsh_powell` stay live as the primitives the new colouring still borrows.
**Never assign labels by cycling a palette by scene index** — with more
classes than palette entries some neighbouring pair always collides, and
*which* pair depends on node-add order.

## 4. The shipped map

28 × 28 m, wall centerlines 0.6 m inside the edges. 19 walls, 106 props
(72 boxes, 27 columns, 7 wedges), two sound sources, one cat.

```
 z=0.6  +----------+---------------+------+-----------------+
        |          |               | cor  |  RADIO ROOM     |
        |  spawn   |   FAN ROOM    | ri   |  (its only door |
        |  room    |               | dor  |   is the south) |
 z=8.0  |          +---------+-----+      +--------+--------+
        |          |         | east|      |                 |
        |          |  hall   | room|   (doorway z 10..13)   |
 z=13   +----+     |         |     |      |                 |
        |nook|     +---+     |     |      |                 |
 z=19.4 +----------+---+-----+-----+------+                 |
        | workshop |  south corridor | store  |    yard      |
 z=27.4 +----------+-----------------+--------+--------------+
        x=0.6      x=8      x=14   x=19.4    x=21.4      x=27.4
```

The hero wakes at `(3, 0.9, 4)` facing yaw `-1.9`. The **radio room's west
wall is the fan room's east wall**: from `(18, 4)` the fan is unobstructed
at image 0.75 and the radio is one wall away at 0.30 — a louder source,
muffled, against a quieter one in clear air. That adjacency is the point of
the layout.

## 5. Map invariants that are tested, not eyeballed

`game/tests/map_test.gd` reads the **shipped scene** back through the level
root, so these hold however it is edited:

- every wall is axis-aligned; the occluder table matches `sight::wall_rect`;
- the spawn is inside the bounds; the demo tap sits on the dividing wall's
  face;
- the census: 19 walls, 72/27/7 props by shape;
- **the seam law, per face** (`test_shipped_touching_boxes_draw_their_seam`):
  every distinct label one touching solid carries, against every distinct
  label the other carries, at least `MIN_SEP` apart — unless the merge law
  itself fused them, which the test reads off `explain_oids`' `superfaces`
  rather than from a hand-kept list. Nothing here depends on which face is
  ordinal 0;
- **`faults == []`** (`test_shipped_level_has_no_label_faults`): the
  merge law's own postcondition over the class graph, reported back. It
  cannot fail by construction and is not what pins the bake — see
  [Engineering — Debugging and Observability](Engineering-Debugging-and-Observability)
  for exactly what it does and does not prove;
- **`starved == 0`** — the colouring never fell back to an unsatisfiable
  class (`test_shipped_level_derives_with_no_starved_classes`);
- **the wall junction merges its cap and separates its corner** — a live
  structural pin on real `WaveWall` meshes (BorderNorth/DividerNorth),
  proving the merge law through the real node → mesh pipeline, not a bare
  fixture;
- **nothing buried in a wall** — a prop inside one is invisible from the far
  side and unreachable from the near one, and no engine system would notice;
- **nothing through the floor or ceiling, nothing outside the room**;
- **no solid melts into a sound source it touches** — creatures and sources
  are anchors that never enter the colouring, so this holds by construction
  now rather than by a palette gap the old box census could not see.

#### Nested and inherited scenes have a flat semantic oracle

`game/tests/fixtures/scene_composition/` carries five test-only scene
artifacts:

- `nested_prop.tscn` — a plain-root nested prop scene with a named coplanar
  overlap and a named face-to-face seam;
- `base_room.tscn` — a plain-root room containing `WaveRun`, `WaveWall`,
  `SoundFan`, `WaveCat`, `WaveSpawn`, and the nested prop instance;
- `inherited_room_variant.tscn` — a true inherited scene that overrides
  `Fan.volume` to `0.6` and adds an authored `SoundRadio`;
- `composed_level.tscn` — that inherited room under a translated,
  quarter-turned plain `Node3D` group; and
- `flat_level.tscn` — an independently authored, hand-transformed flat oracle
  with the same semantic gameplay content.

`game/tests/scene_composition_test.gd` compares the composed and flat scenes by
explicit semantic path maps, not instance IDs or matching leaf names. Its six
scene-behavior cases prove that the explicit wall, generated run wall, four
props, two sources, cat, and spawn reach their relevant live and retained
outputs exactly once while the grouping roots contribute none. They pin
world-space wall centerlines and occluder rectangles/spans, source and cat
transforms, prop AABBs, spawn pose, the inherited volume override and Radio
addition, the authored wall's private body/mesh/collider frame, and a real
physics-ray hit.
The seventh oracle-integrity case rejects malformed dynamic mesh-array slots
and non-finite real `ArrayMesh` faces, making this a seven-case final suite.

The suite compares semantic superface membership and then reads actual
`Mesh.ARRAY_CUSTOM0` bytes. The named run/cross-wall and shelf/crate
same-facing coplanar overlaps carry bit-identical labels within each fixture;
the named face-to-face prop seam remains at least `MIN_SEP = 0.08` apart.
Numeric palettes are deliberately not compared between the independently
coloured scenes. The healthy fixtures also report zero placement, warning,
paint, occlusion, and label faults.

`MIN_SEP` and the label-role table are owned by
`rust/src/render/labels.rs`. `COPLANAR_EPS` and `PATCH_EPS`, and therefore the
same-facing coplanar merge predicate, are owned by
`rust/src/render/superface.rs`. `game/tests/probe/editor_prefab_probe.gd` owns
the complementary editor-mode inheritance, ownership, duplication, disk, and
warning contract.

## 6. Authoring recipe

1. Drop `WaveWall` nodes; set `length`; rotate freely (it snaps). Leave a
   gap between two segments for a doorway.
2. Drop `WaveProp` / `WaveColumn` / `WaveWedge` for furniture. Remember the
   origin law — and use the size knobs, never the S key: a prop folds a
   scale into its knob and hands the node back at 1, a wall throws it away.
   Both say so, naming the node.
3. Drop a `SoundFan` / `SoundRadio` where the room should hum. The FIRST
   source in scene order is what the dev demo tap aims at.
4. Drop a `Marker3D` named `SpawnPoint`, on the floor, rotated to face.
5. Set the level's `extents` to cover the plan.
6. Run the suites. If `starved` appears in the log, the geometry is denser
   than five ids can colour — spread it or widen `WORLD_OIDS`.

Nothing else. No materials, no ids, no tables: the level derives all of it.

### What the recipe does not yet survive (measured 2026-08-10)

The derivation is sound; the *editor* half of the contract has holes. Full
evidence and the staged fix in
**[Research — Editor Authoring](Research-Editor-Authoring)**; the three that
change how you author today:

- **Sound sources and the cat are invisible at edit time.** `SoundFan`,
  `SoundRadio` and `WaveCat` are not `#[class(tool)]`, so they are Godot
  placeholders with `children=0` — placement is blind. (gdext 0.6 will make
  every non-`tool` class a placeholder, so this migration is coming anyway.)
- **The ceiling is drawn in the editor.** `build_slabs()` runs *before* the
  `is_editor_hint()` early return (`nodes/level.rs:119-123`), so a 28 × 28 m
  opaque lid covers the map, and being unowned it has no Scene-dock row and no
  eye icon.
- **The suite pins the census, not just the laws.** Adding one crate fails
  three assertions; adding a room fails five; a third source placed *first* in
  scene order crashes three tests on `sources()[0] as SoundFan`. Meanwhile the
  boot gate (`ci/pipeline.sh:109`) does **not** match `ERROR: WaveLevel`, so
  starved ids, a missing spawn and walls over `MAXW` all pass with exit 0.

Two ceilings worth knowing before planning a map: `MAXW = 32` wall slots with
19 spent (**a doorway costs a segment**), and `DIST_PACK_RANGE = 40.0` against
a current diagonal of ≈38.0.

**Fixed since that audit** (see §1): a wall in a rotated or scaled prefab now
snaps and derives its centerline in the same world space, so **room prefabs
are safe to nest**; a negative size knob folds instead of splitting the mesh
from the collider; a tipped column or wedge stands on the floor instead of
sinking through it; and a node scale is folded into the size knob instead of
being absorbed behind the Inspector's back.

#### Authored scene data and generated live data stay separate

Authored nodes keep the owner assigned by their scene artifact: level grouping
and inherited-instance roots belong to the level scene, base-room children and
the inherited Radio addition belong to the inherited room root, and nested
props belong to the nested prop root. Those authored roots, typed gameplay
nodes, transforms, and exported properties are what a designer edits and what
Godot saves.

Generated walls, slabs, skins, colliders, and source/cat blueprint limbs have
no scene owner. `rust/src/nodes/run.rs` owns `RunSeg*` generation;
`rust/src/nodes/wall.rs` and `rust/src/nodes/solid.rs` own private wall and
solid limbs; `rust/src/nodes/fan.rs`, `radio.rs`, and `cat.rs` own their
blueprint limbs; and `rust/src/nodes/level.rs::build_slabs` owns `WaveFloor`
and `WaveCeiling`. Builders clear their named generated children and rebuild
them idempotently. Designers must not edit, reparent, or assign an owner to
those nodes.

Measured in Godot 4.7.1 editor mode, the composed fixture settles with exactly
48 ownerless generated descendants. Duplication with
`Node.DUPLICATE_USE_INSTANTIATION` settles back to exactly 48, not zero or 96,
with one `WaveFloor`, one `WaveCeiling`, and one `RunSeg1`. Packing the settled
duplicate and reloading it rebuilds the same live data from the saved authored
scene while the saved `SceneState` contains none of the generated names. The
editor proof is `game/tests/probe/editor_prefab_probe.gd`; its pipeline owner
is `tools/probe_editor_prefabs.sh`.
