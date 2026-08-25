# Research — Editor Authoring for Non-Programmers

*Can a designer who never opens a `.rs` or `.gd` file, never runs `cargo`, and
ideally never opens a terminal use the Godot editor to move, add and remove
objects in this game — and see the result?* Researched 2026-08-10 against
`main` @ `b01632e`, Godot 4.7.1.stable, gdext 0.5.4, by seven parallel audits
each re-run by an adversarial verifier. Every claim below is a command output,
a `file:line`, or a cited URL; refuted claims are carried in §7 rather than
deleted.

**Verdict: yes, and the hard half is already built.** The obstacles are the
edges — binary delivery, edit-time visibility, the test gate — plus **one
silent correctness bug** (§4, B8) that made room prefabs impossible. That bug,
and the three authoring traps in §3(iv), were **fixed on 2026-08-10**; each is
marked in place, with its measurements kept.

---

## 1. What already works

This codebase was written with designer authoring in mind and much of it
landed. Measured in a live headless editor, not inferred:

- **The four solids are genuinely authorable.** `WaveWall` (`wall.rs:31`),
  `WaveProp`/`WaveColumn`/`WaveWedge` (`props.rs:40,115,240`) and `WaveLevel`
  (`level.rs:93`) carry `#[class(tool, …)]`. Dropping one yields `children=2`
  — a `MeshInstance3D` and a `CollisionShape3D` — in the same frame. Every
  knob reshapes mesh, collider **and** origin lift together, live:
  `length 26.8 → 3.0` moved the AABB from `S(27.1, 3, 0.3)` to `S(3.3, 3, 0.3)`;
  `WaveColumn.height 2.2 → 2.5` also re-lifted the limb `y 1.1 → 1.25`.
- **The axis law teaches itself.** A 30°-rotated wall prints the `wall.rs:110`
  warning and comes back at `rot=(0,0,0) scale=(1,1,1)`.
- **Object ids are fully automatic.** Over the shipped map: 125 solids, ids
  `{0.25: 65, 0.34: 53, 0.43: 7}` — three of five `WORLD_OIDS` slots — 80
  touching pairs, max clique 3, **0 melted pairs**. The id budget is a
  *programmer's* concern; a designer never meets it.
- **Grouping folders and instanced sub-scenes already work.**
  `WaveLevel::collect` (`level.rs:487-505`) recurses unconditionally. A
  `Table.tscn` of 5 `WaveProp`s instanced twice gives `SOLID COUNT: 11`,
  correct per-part ids, 0 melted pairs, and parent transforms compose exactly
  (a 37°-rotated instance measured `1.080 × 0.050 × 1.021` against the
  analytic `1.0798 / 1.0208`). Converting the shipped table to
  `scenes/props/table.tscn` + one `ExtResource` line left the suite green with
  a byte-identical oid histogram. **The prefab route costs zero engine code.**
- **Editor save is lossless.** 130 nodes in, 130 out; every `unique_id`
  preserved; the ~256 engine-built limbs are *not* serialized (`owner == null`,
  so `PackedScene::pack` drops them). The diff is cosmetic normalisation only
  (a `uid=` header, `5 → 5.0`, properties equal to their `#[init]` default
  elided). The full 137-case suite runs green on the re-saved file.
- **Materials and the pulse pool inject themselves** (`level.rs:143-179`).

`unique_id=` is a **stock Godot 4.7 `.tscn` key** (reproduced by saving a bare
scene). But `level_01.tscn`'s ids are the sequential run `100000001…100000125`
with no `uid=` header, so that file has still never been through the editor.

#### True inheritance and nested ownership are measured on Godot 4.7.1

The regression fixture now measures ordinary nested scenes and a true Godot
inherited scene through the official `PackedScene` and `SceneState` APIs. For
`inherited_room_variant.tscn`, `get_base_scene_state()` is non-null. Its local
`SceneState` records are exactly `.`, `./Fan`, and `./Radio`; `./Fan` carries
the authored `volume = 0.6` override and `./Radio` is owned by `.`. The base
room represents `./NestedProp` as an ordinary owned scene instance of
`nested_prop.tscn`.

The exact local `SceneState` record counts are 5 for `nested_prop.tscn`, 7 for
`base_room.tscn`, 3 for `inherited_room_variant.tscn`, 3 for
`composed_level.tscn`, and 11 for the independently flat `flat_level.tscn`.
The already inherited variant and composed top-level fixture are opened as
main edited scenes with `PackedScene.GEN_EDIT_STATE_MAIN` and added to the tree
before global transforms are read. `GEN_EDIT_STATE_MAIN_INHERITED` is not used:
that mode is for creating an inherited scene from its base, not for opening an
already inherited artifact.

The runtime half is held by `game/tests/scene_composition_test.gd`; the editor
and `SceneState` half is held by
`game/tests/probe/editor_prefab_probe.gd`. The five fixture files live under
`game/tests/fixtures/scene_composition/` and are test content, not shipped
levels.

## 2. The one thing the editor can never be

Every `MeshInstance3D` in the edited scene reports `material_override = null`,
because `WaveLevel::inject` is only called from `main.gd:91` at runtime. The
editor renders **default-lit grey solids** — the exact inverse of the shipped
black-background thin-white-outline image.

**The editor shows placement; perception requires pressing Play.** This is not
a defect to fix: the player's image is a full-screen post pass over a
runtime-only 64-slot pulse pool, so an in-viewport preview means a second
composition root and an editor clock, for a preview that is black until
something emits. The effort belongs in *visibility of the contract* — gizmos,
configuration warnings — and in a fast play loop. Document it as **blueprint
mode**.

## 3. The five walls a designer hits

### (i) They cannot get a working editor

`game/unseeing.gdextension` points every key at `res://../rust/target/release/…`
— *outside* the Godot project — and `target/` is gitignored. On a fresh clone:
`Can't open GDExtension dynamic library` → `Cannot get class 'WaveWall'` ×19,
`'WaveProp'` ×72, … → ~174 stderr lines, and an `EditorPlugin` probe reports
`root class=MissingNode children=129`. Unblocking it needs rustup, the pinned
`1.97.1` toolchain, five targets and `cargo build --release` — the three things
the premise excludes.

A *stale* dylib is worse because it half-works: the Aug-5 binary loaded, and
silently degraded **35 of 130 nodes** to placeholders while reporting errors
pointing at `main.gd`. Nothing detects it — `compatibility_minimum = 4.7` gates
the *engine* version, not the library's currency.

macOS ships **arm64-only** (`file …dylib` → `Mach-O 64-bit arm64`) against
`export_presets.cfg:68` `architecture="universal"`; no `lipo` step exists
anywhere in `ci/`, `tools/` or `deploy.sh`.

### (ii) They cannot see what they place

`SoundFan` (`fan.rs:58`), `SoundRadio` (`radio.rs:63`) and `WaveCat`
(`cat.rs:52`) are `#[class(init, …)]` with **no `tool`**. Measured:
`Fan children=0`, `Radio children=0`, `Cat children=0` against
`BorderNorth [WaveWall] children=2`. They are Godot *placeholders*, so no Rust
runs at all (`Cannot call GDExtension method bind 'reach' on placeholder
instance`). The Inspector works and values save correctly; the viewport shows
nothing. **Placing a sound source — the most spatially consequential act in a
game about sound — is done blind**, with no housing, no reach sphere
(`reach = FULL_REACH × volume`, `sound_source.rs:43`, `FULL_REACH = 12.0`) and
no beam cone.

gdext already warns on every editor boot that **v0.6 will convert every
non-`tool` class to a placeholder**, so this migration is coming regardless.

`build_slabs()` runs *before* the `is_editor_hint()` early return
(`level.rs:119-123`), so a **28 × 28 m opaque ceiling** is drawn over the whole
map at edit time — two unowned `StaticBody3D` at `(14, ±, 14)`,
`aabb = S(28, 0.1, 28)`, `visible=true`. Being unowned they have **no Scene-dock
row and no eye icon**: the designer has no handle on the thing blocking
top-down layout.

Nothing the engine knows reaches the editor:
`grep -rn "configuration_warning|Gizmo|EditorPlugin|export_tool_button|export_group"
rust/src/ game/scripts/` → **0 hits**. No class has an icon. `register-docs` is
absent from `rust/Cargo.toml:13`, so the best documentation in the project —
`props.rs:16-21`'s origin law, `fan.rs:70-72`'s "volume is also reach" — never
reaches the Inspector. Of 15 `#[export]`s, 7 carry ranges and **all 7 are on the
sound sources**; every shape knob a designer actually places is `hint=0`.

### (iii) Their edit breaks the build

Eighteen assertions pin today's map — `map_test.gd:112,113,114,115,118,121,
122-124,197,202,221,222,223,269,316,372`, `wiring_test.gd:52,69`,
`demo_tap_test.gd:28`. Measured:

| designer act | result |
|---|---|
| move a prop within a room | **green** (17/17) |
| add one crate | 3 failures |
| delete one prop | 3 failures |
| add two walls (a room) | 5 failures |
| move the cat / the spawn | 1 / 2 failures |
| add a third source **first** in scene order | 10 assertions, incl. **3 nil crashes** at `map_test.gd:135/148/175` (`sources()[0] as SoundFan`) |

Two failing pins (`:269`, `:372`) sit at the *top of the tests carrying the real
laws* (seam law `:286`, buried-prop law `:386`), so "keep the laws, drop the
counts" is surgery inside four functions. `ci/pipeline.sh:116` runs the suite,
`deploy.sh:31` runs the pipeline, `.github/workflows/test.yml` runs it on every
push — and the message is `Expecting: 72 but was 73`, which reads like a bug.

Meanwhile the cheap gate is **deaf to every loud thing `WaveLevel` says**.
`ci/pipeline.sh:109` greps `SCRIPT ERROR|SHADER ERROR|Parse Error|ERROR: Failed
to`. Measured with **exit 0 and 0 hits**: id starvation (`level.rs:387`), a
deleted spawn (`level.rs:324`), and 33 walls over `MAXW` (`level.rs:410`). The
boot check passes a level whose seams do not draw and whose walls do not
occlude.

There is also a **hole in the seam law exactly where the designer works**: two
sound sources placed touching each other melt into one silhouette and nothing
catches it. `_painted_boxes` (`map_test.gd:231-255`) excludes sources, and
`test_no_solid_melts_into_a_sound_source_it_touches` only compares sources
against world solids. `oid_palette.rs:66-71` names the hazard in prose; no test
enforces it.

### (iv) They must do arithmetic a programmer should have automated

`grep -o 'parent="[^"]*"' game/scenes/level_01.tscn | sort | uniq -c` →
`129 parent="."`; `ext_resource`/`sub_resource` count → **0**. **There is no
unit of "an object."** The table (`level_01.tscn:96-114`) is five `WaveProp`s:
30 numbers expressing 7 decisions, the other 23 hand-derived
(`top y = 0.7 + 0.05/2`). Deleting "the table" means selecting five nodes
related only by a name prefix; **rotating a table 20° is not expressible at
all**.

Walls are centre+length, but every design decision — especially a doorway — is
*ends*. The shipped doorway is length 9.4 at z=5.3 plus length 6.4 at z=16.2:
four numbers derived from four others (0.6, 10.0, 13.0, 19.4) that appear
**nowhere in the file or the Inspector**.

The spawn is matched by the magic string `"SpawnPoint"` (`level.rs:499-501`).
Rename it → the hero wakes at `(0, 0.9, 0)`, sealed outside the border walls.
Duplicate it → the copy is **silently ignored** (`get_or_insert` keeps the
first). The demo tap is taken from `source_children.first()`
(`level.rs:328-335`), so reordering the Scene dock re-aims it.

`WaveProp` is **centred** on its node while `WaveWall`/`WaveColumn`/`WaveWedge`
**stand** on theirs, so a crate dragged onto the floor plane half-sinks and
fails `map_test.gd:407` — the single most natural authoring action.

**Three of the defects first recorded here are FIXED** (2026-08-10, see
[Mechanics — Level and Objects](Mechanics-Level-and-Objects) §1 for how each
now behaves). They are kept below because the *measurements* still document
what a designer would otherwise hit:

- **Scale, opposite on the two halves of one vocabulary.** A `WaveProp` under
  `scale=(4,1,2)` drew, collided and coloured correctly at `2.0×0.5×1.0` while
  the Inspector still reported `0.5`; `WaveWall` discarded its own scale and
  warned. Now a prop **folds** the scale into its knob and resets the node to
  1, warning by name — a column, having one radius against three components,
  takes the axial part exactly and the larger of X/Z across, and says the
  ellipse it could not be.
- **A negative size knob desynchronised collider from mesh** — `BoxMesh`
  accepts it, `BoxShape3D` rejects it and keeps its default, and the one
  diagnostic **names no node**. Every knob on all four shapes now folds the
  sign to its magnitude (`solid::SignFold`) and names the node once,
  deferring the warning until the node HAS its authored name (a scene load
  sets properties before adding the node to its parent, when it is still
  `@StaticBody3D@7`).
- **A tipped column or wedge sank through the floor** — the "stands on its
  node" lift was a local half-height, so a barrel at `rotation.z = π/2`
  reported `boxmin.y = −0.300`. Standing is now read in world space, off the
  shape's own support, and re-read on every transform change.

### (v) They cannot run or ship what they made

F6 on a level is a black screen and four red errors — there is no camera and no
player in that scene (the only `Camera3D` is constructed at `player.rs:150`).
A second level is a **code change**: `main.gd:23` is
`const LEVEL_SCENE := preload(…)`, resolved at parse time. Play is a one-way
door (fullscreen + captured mouse), and there is no "play from here".

## 4. THE BUG: the wall snap is local, the occluder is global — FIXED

**Fixed 2026-08-10.** `snap_to_axis` now derives its quadrant from the GLOBAL
basis (`level_plan::basis_quadrant`, read off the X column) and writes the
GLOBAL transform, which annihilates inherited scale with the same stroke;
`segment()` re-derives the quadrant from the same global transform it takes
its origin from, so the stored field is gone and the two cannot drift apart
in time either. The suite that could not exist before is in `level_test.gd`:
a wall under a rotated `Node3D`, and under a rotated AND 2×-scaled one, with
`wall_segments()` held against the wall's own drawn mesh AABB in world space.
**Room prefabs are safe to nest.** The diagnosis below is kept as the record
of how it was found.

`WaveWall::snap_to_axis` (`wall.rs:105-118`) read `get_transform()` and
`get_rotation().y` and writes the **local** basis. `WaveWall::segment`
(`wall.rs:96-98`) reads `get_global_position()`, and
`level_plan::wall_segment` (`level_plan.rs:103-110`) then *synthesises* an
axis-aligned segment from the **local-derived quadrant**.

Under a rotated parent the two disagree. Measured two ways:

- a `Room.tscn` instanced at an exact quarter turn: `RoomC/North` draws
  `boxmin=(3.85, 0, 11.85) boxsize=(0.3, 3.0, 4.3)` — a Z-run at x=4 — while
  its derived segment is `(2.0, 14.0, 6.0, 14.0)` — an X-run at z=14,
  **perpendicular**;
- wrapping the shipped `FanRoomSouth` in a 90°-rotated `Node3D`: the drawn AABB
  moves from `(6.25,0,7.85)` to `(10.05,0,4.05)` while `seg[6]` stays
  **bit-identical**.

Parent **scale** is the same bug: a wall in a 2× room draws 8.6 m and occludes
4.26 m; a sight probe through the drawn wall reports `shader_walls_crossed=0`.

**No warning fires** — the local basis already equals the snapped local basis —
and `map_test.gd` stays green, because `wall_segment` synthesises an
axis-aligned segment, so the axis-alignment assertion structurally cannot catch
it. It fails in the one direction that matters: **sound passes through walls
you can see, and is blocked by air you cannot.**

This was the single fact that made room prefabs impossible. The fix was to
derive the quadrant from the global basis and write `set_global_transform` — a
unit-column global basis annihilates inherited scale too. Verified
arithmetically on the failing case before it was landed: global yaw π/2 →
`yaw_quadrant = 1` → `wall_segment((4,0,14), 4.0, 1) = (4, 12, 4, 16)`, which
matches the drawn box.

## 5. Three invisible content ceilings

All three report only at runtime, in the Output panel, because
`WaveLevel::ready` returns before `derive()` under `is_editor_hint()`
(`level.rs:121`) — **that single early return is the common root of the
ceiling, the missing warnings, and the deaf CI gate.**

| ceiling | value | headroom |
|---|---|---|
| wall slots | `MAXW = 32` (`sight.rs:32`) | 19 used ≈ 13 segments ≈ 3 rooms; a doorway *costs a segment* |
| map diagonal | `DIST_PACK_RANGE = 40.0` (`pulse_pool.gdshaderinc:15`) | current diagonal ≈ 38.0; a 32×28 map already fails `shader_contract_test.gd:96` |
| object-id channel | 13 ids spent, `MIN_SEP = 0.08` | **saturated** — a sweep of [0,1] finds **no** value ≥ 0.08 from all 13 |

Raising `MAXW` is not free: `wall_crossings_from` runs inside `reveal_at`'s
per-pulse loop, cost `O(live pulses × walls)` **per fragment**, on
`gl_compatibility`/WebGL2 everywhere. Warn now; raise only behind a frame-time
measurement.

## 6. The staged plan

The "as little code in Godot as possible" rule survives intact: everything
below is Rust except **one line of GDScript and one `[icons]` ini block**. The
fact that dissolves the apparent tension: **a godot-rust `EditorPlugin` needs no
`plugin.cfg`, no `addons/` folder and no GDScript** — plugins register
automatically, proven live (a `#[class(tool, init, base=EditorPlugin)]` opened
the shipped level headlessly, added an owned `WaveWall` through
`EditorUndoRedoManager`, packed and saved it, with zero files added under
`game/`).

**Stage 0 — corrections that cost nothing (½ day).** Delete the false
`game/README.md:46-48` warning ("never open scenes before this build, or the
editor will strip the engine node types") — measured false, and it is actively
keeping a designer out of the editor; replace the old duplication instruction
with the measured contract: in the tracked composed fixture on Godot 4.7.1,
`Node.duplicate(Node.DUPLICATE_USE_INSTANTIATION)` settles from 48 ownerless
generated descendants to 48, with exactly one `WaveFloor`, one `WaveCeiling`,
and one `RunSeg1`. A doubled set is a regression, not the supported behavior.
`game/tests/probe/editor_prefab_probe.gd` measures the complete inventory
after tree entry rather than inferring it from a screenshot or an internal
walk count. This regression does not exercise GUI Ctrl+D, so no Ctrl+D
behavior is claimed; skip the `lid` slab under `is_editor_hint()`; make the
tool `ready()`s idempotent.

**Stage 1 — install it, open it, see it, be told when you break a law (≈1 week).**
CI-published per-platform engine zip (macOS universal via `lipo`) + a
double-clickable `tools/fetch-engine` unzipping into the path the existing keys
already point at — the pattern Terrain3D, godot-jolt and the canonical
GDExtension template all use; **do not** add `*.editor` keys pointing elsewhere
(that re-creates the stale-dylib failure in a form CI cannot see), and **do not**
commit the dylib (3,995,136 B sails under the 5 MiB pre-commit guard, and
CLAUDE.md's own revisit trigger is revision 5). Then `#[class(tool)]` on the
three source/creature classes **with a restructured `ready()`** (limb geometry
always built, wiring behind the injection gate; `WaveCat` also needs
`set_physics_process(false)` — a `@tool` node really does tick, measured
`process=60 physics_process=25 editor_hint=true`, and `cat.rs:152` runs
`move_and_slide`, so an owned cat would wander the viewport and Ctrl+S would
write its drift into the scene). Then `get_configuration_warnings` — the
cheapest high-value lever in the audit, entirely unused, shipping **nothing** to
web. Then icons, `#[export(range, suffix)]`, and `register-docs` behind a
non-default feature.

**Stage 2 — their edit survives CI (≈3–5 days, mostly `game/tests/`).** Split
`map_test.gd` into `level_invariants_test.gd` (the nine level-agnostic laws,
freed of their census pins, with `:404`'s hard-coded `0.4/27.6` replaced by the
level's own extents and the `:318` loop guarded against reading out of bounds)
plus a **regenerable golden emitted from Rust** (`#[func] plan_json()` — cheaper
than a `@tool` GDScript file, and note `ci/pipeline.sh:97` lints only
`game/scripts` and `game/tests`, so a `game/tools/*.gd` would escape the
linters). De-index the `sources()[0] as SoundFan` casts. Add the missing
source-vs-source seam law. Expose `starved_oids()` / `walls_truncated()` /
`has_spawn()` as `#[func]`s so warnings and tests read the same numbers. Widen
the boot grep with an explicit allowlist, **not** a catch-all `^ERROR:`. A
designer-facing `tools/check_level.sh` **must** pass `--ignoreHeadlessMode` —
without it gdUnit4 6.2.0 exits 103 having run zero tests, which looks exactly
like a broken level.

**Stage 3 — build a room, play it, ship it (≈1–2 weeks).** The global-space
wall snap (§4) is done. Build the prefab library (`scenes/props/*.tscn`, then
`scenes/rooms/*.tscn`) — zero engine code, but plan for id churn: `oid_palette`
breaks Welsh–Powell ties **by scene index** (`oid_palette.rs:231`), so
re-nesting 130 siblings changes every tie-break and may reassign ids map-wide.
The colouring stays *valid*; the golden must be regenerated, which is why
Stage 2 comes first. Kill the doorway arithmetic with `from`/`to` on `WaveWall`
or a `WaveRun` with openings — **the composite-that-emits-`WaveProp`-children
pattern costs zero id budget** (children colour from `WORLD_OIDS` because Godot
readies children before parents), whereas a composite painting its own limbs
would need central ids and **the channel has none left**. Add a typed
`WaveSpawn` collected by class, erroring on zero *and* on two. Add
`@export var level_scene: PackedScene` — **this is where Godot code is spent,
and it is unavoidable today** because `main.tscn` is a single empty `Node3D` and
the whole composition root is imperative GDScript (3,814 lines of GDScript
against 10,852 of Rust — the rule is already strained exactly here). Moving the
composition root into a Rust `UnseeingGame` node is the right long-term answer
and a separate project.

**Stage 4 — optional gizmos and a dock (≈1–2 weeks, pure Rust).** Verified
working headlessly: Godot called `has_gizmo(WaveWall) -> true` and `redraw`
repeatedly, with the full handle API generated. Highest value: a **source reach
ring** and beam cone, then wall end-handles through `EditorUndoRedoManager`.
Measured shipping cost: +3,377 B gzip for a minimal plugin, +25,823 B gzip for
plugin + gizmo + inspector; the classes are `InitLevel::Editor` and
`gdextension_editor_add_plugin` is entirely `#ifdef TOOLS_ENABLED`, so they are
never registered in an export template. Watch `reloadable = true` +
`EditorPlugin` (gdext #1132) and keep `enter_tree`/`exit_tree` symmetric.

#### Duplication and disk round-trip preserve authored composition

The composed main-edited fixture settles with 48 generated descendants, all
ownerless. Calling `Node.duplicate(Node.DUPLICATE_USE_INSTANTIATION)`, adding
the duplicate to the tree, and polling its concrete inventory settles to the
same 48 ownerless descendants — exactly one `WaveFloor`, one `WaveCeiling`,
and one `RunSeg1`, with no missing set and no doubled ghost set.

Packing that settled live duplicate, saving it to a unique `user://` `.tscn`,
and loading it with `ResourceLoader.CACHE_MODE_IGNORE_DEEP` preserves the
inherited-room base link, the ordinary nested-prop instance link, the
`Fan.volume = 0.6` override, the added `SoundRadio`, every authored node, and
the exact authored owner relationships. The recursive saved `SceneState`
contains no generated `RunSeg*`, slabs, wall bodies, skins, colliders, or
source/cat blueprint limb names. Entering the reloaded scene rebuilds those
ownerless nodes. The probe removes its unique temporary file before exit and
again from its finalizer as a fail-safe.

Editor warning watching also crosses the full composed path. Moving
`PlainGroup/InheritedRoomVariant/NestedProp/SeamRight` from local `y = 0.5` to
`y = 0.0` increases `WaveLevel.derive_count` and produces exactly:

```text
WaveLevel: 'PlainGroup/InheritedRoomVariant/NestedProp/SeamRight' is sunk through the floor — its box spans y -0.50..0.50, and the floor's top is at y 0.00. What is under the slab never draws, never sounds and cannot be walked into. A WaveProp is CENTRED on its node, so dropping one on the floor plane buries exactly half of it, while a wall, a column and a wedge STAND on theirs. Lift the node until the whole shape clears y 0.00.
```

The invalid state holds one derive count for three observed frames. Restoring
local `y = 0.5` raises the count again, clears the warning, and then holds the
repaired derive count for three observed frames. The count is a change-and-
settle witness only; no absolute number of derivations is part of the contract.
Both ready and warning polls are bounded and add no arbitrary sleep.

### Explicitly rejected

| | why |
|---|---|
| **`#[class(internal)]`** to tidy the Create Node dialog | **data-destroying on 4.7**: `internal` sets `is_exposed = false`, `ClassDB::instantiate` defaults to `exposed_only = true` and hard-fails (`class_db.cpp:595`) — the very call the scene loader makes. Measured: 7 nodes degraded to bare `Node` and **one Ctrl+S wrote `type="Node"` permanently** |
| commit the dylib / git-lfs | under the 5 MiB guard so nothing would stop it; LFS is a recorded rejection (the bare-repo deploy ships pointer files silently) |
| `GridMap` + `MeshLibrary` | batches cells into shared mesh instances, destroying the per-object id the seam law needs *(UNVERIFIED)* |
| a brush/CSG builder (Cyclops, TrenchBroom) | the four solid shapes *are* the blockout vocabulary |
| level-as-`Resource` / in-game editor | forfeits the viewport, gizmos, snapping, multi-select and undo — the only things a spatial designer needs. The `.tscn` is already the data model and is text |
| an in-viewport perception preview | see §2 — document blueprint mode instead |
| editor grid-snap as a shipped default | snap state lives in `game/.godot/editor/…-editstate-*.cfg`, and `.gitignore:2` is `game/.godot/` — per-machine, not committable. Teach it in the README |
| "compile from the editor" addons | removes the terminal, not the toolchain |

## 7. Refuted — do not act on these

- **"A symlinked `rust/target` breaks the GDExtension load on macOS."** False;
  four symlink shapes all loaded. Only a *dangling* link reproduced it.
- **"`#[class(internal)]` merely hides a class from the Create Node dialog."**
  See above — it removes it from every instantiate path.
- **"`register-docs` costs the shipped build nothing."** Inverted: **+82,688 B
  (+2.07%)** of plaintext that "cannot be stripped automatically for exported
  games", recoverable from the deployed wasm.
- **"Roughly four free bands remain in the object-id channel."** Zero.
- **"Raising `MAXW` costs only uniform array size."** See §5.
- **"An editor Ctrl+S round-trips the file."** An *unmodified* scene saves as a
  no-op — Godot skips clean scenes.
- **"Every authoring act breaks a test."** *Moving* a prop is green (17/17).
- **"Adding one object fails 6 census tests."** 8 assertions over 7 tests,
  **three of them real design violations** — including
  `test_every_solid_stands_inside_the_room` firing on a crate dropped at y=0,
  the most designer-relevant failure of all.
- **"The `.gdextension` cannot express macOS architecture."** It can; the
  defect is the missing `lipo` step.

## 8. Still unverified

1. Icon rendering in the Create Node dialog (`[icons]` parsing is confirmed in
   Godot's source; one audit screenshotted the dock, another could not confirm
   headlessly).
2. `register-docs` reaching the Inspector tooltip end to end.
3. A **web export with an `EditorPlugin` compiled in** — size deltas were
   measured on a side module; the full export never ran.
4. Whether a zeroed demo tap actually reddens the browser smoke gate.
5. `test/repo_hygiene.sh` with eight new SVG + `.import` pairs.
6. ~~`WaveColumn`/`WaveWedge` under **non-uniform** node scale~~ — settled by
   the 2026-08-10 fix: the scale is folded into the knobs and the node reset
   to 1, so no prop shape is ever drawn or collided under a scale at all. A
   wedge takes it exactly; a column takes the axial part exactly and the
   larger of X/Z across, warning that an elliptic cylinder is not in the
   vocabulary. (The raycast half stands: in-audit rays returned `none`
   because bodies were queried in the frame they were added — step a frame
   first.)
7. **Cold-machine install cost** — `cargo build --release` measured 1m19s–1m43s
   *warm*; a run with no `~/.cargo`/`~/.rustup` is the number the designer
   actually experiences.
8. What happens when a designer opens the project with a **different Godot
   version**.
9. Re-nesting the whole map into prefabs and re-running the colouring end to end
   (one single-prop conversion was, and stayed green).
10. Everything GUI-only: all editor work was headless, confirmed structurally
    plus two screenshots.
