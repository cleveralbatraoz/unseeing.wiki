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
`rust/src/oid_palette.rs` (**the object-id budget**),
`game/tests/map_test.gd` (the shipped map's invariants).

---

## 1. The four solids

All four reach the level through **one** door, `trait WaveSolid`:
`set_material`, `set_oid`, `oid`. The level collects them with
`Gd::try_dynify::<dyn WaveSolid>()` and names none of them. A fifth shape is
a new file plus one `mod` line.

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
4. **Object ids** — the graph colouring (below).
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

## 3. THE OBJECT-ID BUDGET

The G channel is one number in `[0, 1]` and every object has to fit in it.
Most do not need their own: six **world ids** (`WORLD_OIDS`) are handed out
by the colouring and reused wherever no pixel shows two solids meeting. What
needs a **fixed** id is anything the colouring cannot see.

```
 id    who                                     assigned in
 ----  --------------------------------------  ------------------------
 0.15  the FLOOR slab                           nodes/level.rs
 0.05  }                                        nodes/level.rs, by the
 0.25  }                                        colouring below: reused
 0.34  }  WORLD_OIDS — every wall, box,         freely between solids
 0.43  }  column, wedge and SOUND SOURCE ROLE   and source roles that
 0.52  }  in the level                          never touch
 0.61  }
 0.70  the companion cat                        nodes/cat.rs
 0.82  the hero's legs and torso                nodes/hero.rs
 0.90  the CEILING slab                         nodes/level.rs
 0.96  the hero's arm and cane                  nodes/hero.rs
```

**A sound source no longer carries a fixed id.** Earlier the fan's housing
and blades and the radio's case and fascia were `Fixed` anchors the world
colouring had to steer clear of. Now every source publishes
`role_count()` roles through `SoundSource` (a fan is two: housing and
blades; a radio is two: case and fascia), and `WaveLevel::assign_oids`
enters each ROLE into the SAME six-slot colouring exactly as it enters a
wall — appended after the solids, in scene order, all sharing the source's
swept union box. What makes that safe is `Box3::touches`'s own rule: two
roles of ONE source are identical boxes, and equal boxes always touch each
other, so the touch graph forces them apart with no fixed anchor needed —
the same way it forces two touching walls apart. The chosen ids are pushed
back with `SoundSource::set_role_oids(&[f64])`, retagging every limb of each
role (`SourceRig::limb` tags each mesh with its role when it is built, so
the retag knows which limbs belong to which id). Built OUTSIDE a level — a
prefab preview, a standalone test — a source still shows two DISTINCT ids:
each class defaults its roles to the first `role_count()` entries of
`WORLD_OIDS` at build time, and the level's colouring simply overwrites them
once the source is placed.

**Only the slabs remain `Fixed` anchors.** The floor and ceiling are outside
the colouring's own graph (everything stands on the floor, so it would
constrain nothing to include it) and keep dedicated ids, `0.15` and `0.90`,
clear of every `WORLD_OIDS` entry by at least `MIN_SEP`.

One pair still sits closer than `MIN_SEP = 0.08` than the design would
otherwise choose: the ceiling's `0.90` against the hero's cane at `0.96`.
That is accepted rather than protected — the cane paints its own limb
directly and never touches `assign` at all, so there is no `Fixed`
machinery to act on, and a first-person limb cannot interpenetrate world
geometry the way a prop can.

### THE CAPACITY LAW
Within one mutually-touching cluster, **two ids per source plus one per
world solid must fit in the six `WORLD_OIDS` slots**; the seventh starves,
loudly. World solids alone already meet that ceiling on their own — seven
mutually-touching walls exhaust six slots — and a source spends its two on
these same six: a room with a fan, a radio and two walls, all touching,
exactly fills the palette (six coloured boxes, zero starved); one more
mutually-touching object is the one that starves. A starved node is named
in **whichever domain it actually is** — a starved solid's fault says to
move IT; a starved source role's fault says the source costs TWO ids and
moving THE SOURCE is the fix, never a solid that happens to land on the
same numeric slot.

### The colouring
`oid_palette::assign(boxes, fixed, palette)`:

- builds the exact **touch graph** (`TOUCH_EPS = 0.01`, so boxes sharing a
  face exactly — a wall standing on a floor — count as touching),
- bans, per box, every palette slot within `MIN_SEP` of a fixed neighbour it
  touches — today that is only the floor and ceiling slabs,
- colours greedily in **Welsh–Powell order** (most-constrained first, ties
  by scene index) — not optimal (graph colouring is NP-hard) but
  **deterministic**, which is the non-negotiable half: desktop and wasm must
  colour identically or they draw different worlds,
- never panics. A box it cannot satisfy takes the least-contended slot and
  the level reports `starved` loudly.

`WaveLevel::assign_oids` builds the two lists `assign` colours through the
pure, cargo-tested `level_plan::build_coloured_nodes` — solids (their own
census index, one box each) then sources (their own census index, the swept
box, `role_count()`) — which returns a `Vec<ColouredNode>` naming EVERY
coloured box as either `Solid(i)` or `SourceRole { source, role }`. That
two-domain map is what lets a starved index be translated back to the right
kind of node (`starved_coloured_nodes`) rather than a raw position that
could mean either. A source whose rig never built (uninjected, refused)
offers no box and is skipped without shifting any later source's own census
index — each `ColouredNode` carries its OWN index, never a running count.

Cost is `O(n²)` in the box count for the graph, paid once at level build.

**Never assign ids by cycling a palette by scene index.** With more boxes
than entries some neighbouring pair always collides, and *which* pair
depends on the order the designer happened to add nodes in.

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
- **the seam law over all 125 painted solids** — every touching pair
  separated by at least `MIN_SEP`, and ids *reused* between distant ones
  (a run that gave every box its own id would pass the seam law while
  proving nothing);
- **nothing buried in a wall** — a prop inside one is invisible from the far
  side and unreachable from the near one, and no engine system would notice;
- **nothing through the floor or ceiling, nothing outside the room**;
- **no solid melts into a sound source it touches** — a source's roles now
  compete for the same `WORLD_OIDS` slots as any wall or box, so this is one
  more instance of the general seam law rather than a special case, and it
  is the pair the box census structurally cannot see on its own.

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
6. Run the suites. If `starved` appears in the log, the geometry (walls,
   boxes, and every source, which costs TWO ids for its two roles) is
   denser than six ids can colour — spread it, move a source clear of what
   it touches, or widen `WORLD_OIDS`.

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
