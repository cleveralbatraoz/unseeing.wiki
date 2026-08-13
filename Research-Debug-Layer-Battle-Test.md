# Research — the debug layer's first real battle

*2026-08-11 → 2026-08-13. The observability layer described on
[Engineering — Debugging and Observability](Engineering-Debugging-and-Observability)
was built to a doctrine — read structured state, do not stare at frames —
and this is the record of the first time that doctrine was tested against a
real bug and then against a whole-subsystem rewrite. Two campaigns: the
issue #14 root cause, and the 45-commit superface rendering rewrite that
replaced the fix. The instruction that framed both was to note every moment
someone wanted a screenshot instead.*

## The verdict in one paragraph

**The layer wins outright on relational questions and is blind, by
construction, on exactly one axis: whether the truth it reports ever reached
the screen.** It root-caused a rendering artifact with zero pixels and
killed two plausible fixes before anyone spent a GPU on them — that is the
strong result, and it is not a small one. But every time the campaign needed
to know whether a derived value survived the bake, the shader, or the
platform, the structured surface had nothing to say, and someone built a
pixel probe by hand. Worse, when the layer was extended to *guard* the new
law, the guard it grew turned out to be a tautology: it reads the same array
the law wrote, so it can never disagree with it. Structured observation
tells you what the program believes. Nothing in this layer tells you what
the program did.

## What it won, precisely

**Issue #14 was root-caused with no rendered frame at all.** A geometry
census over the derived wall boxes plus `explain_oids` against the running
level established the whole mechanism: `wall_box` padded a wall's centerline
by `WALL_T` at each *end*, so a wall terminating on a partner's centerline
put its end cap exactly in the partner's far flank plane, producing 27
exactly-coplanar overlapping same-facing face pairs on vertical planes (plus
36 horizontal and 12 from flush-authored furniture). Both faces rasterise
under `cull_disabled`; per-pixel depth noise alternates the winner; the two
writers agree in R, B and normal and differ *only* in G, which is why the
noise rode the crease term and nothing else.

**Two proposed fixes died on structured data, with no GPU involved.** The
issue's own "cheapest probe" was `cull_back` — refuted because all 27
vertical pairs are same-facing, so both are front faces and culling removes
none of them. Per-wall depth bias or render priority — refuted because the
`InnerEast`/`InnerSouth` corner needs `InnerEast` to win on one plane and
`InnerSouth` on another, an ordering cycle no per-instance priority
satisfies. Each of those would have been hours of build-render-squint.

That is the case for the doctrine, and it holds. The rest of this page is
where it did not.

## Every time someone reached for pixels

Four in the first campaign; four more in the rewrite. The rewrite's are the
interesting ones, because each marks a specific hole.

1. **"Does the column still read as round?"** (Task 5.) A rebuilt column's
   silhouette now comes from 32 straight segments with radial normals
   instead of the engine primitive. The implementer wanted a screenshot,
   did not take one, and said why: the layer "doesn't cover *does this look
   round*, and a screenshot would be a workaround signal per that doctrine,
   not a substitute for a real probe that doesn't exist yet." The doctrine
   held and the question stayed unanswered. It is still unanswered.
2. **"Did the labels actually reach the screen?"** (Task 8.) The shader flip
   moved G from a per-instance uniform to a per-vertex attribute. No
   structured surface in the layer can observe a vertex attribute after the
   GPU has it, so the reviewer built a windowed GPU probe and read G back
   off real frames — and needed `--fixed-fps 60 --disable-vsync` to stop
   macOS throttling from corrupting the capture. It confirmed the exact
   label set live. Without that hand-built probe, the campaign's central
   claim would have rested entirely on Rust-side belief.
3. **"Is the artifact actually gone?"** (Task 12.) The final structural
   verification says `faults == 0` on the shipped map, and it means only
   that the class graph is self-consistent. To answer the question the issue
   actually asked, someone ran a windowed capture at the real
   `BorderNorth`/`DividerNorth` junction (x=6.4, z=0.45) and run-length-
   encoded a 200-sample strip across the corner: exactly 2 runs (65 px and
   135 px), zero runs of ≤2 px — no speckle. That is the pixel oracle
   [Engineering — Debugging and Observability](Engineering-Debugging-and-Observability)
   still lists as unbuilt, performed by hand. **It is scratchpad-only; no
   gate contains it.**
4. **"Is a label below the safe band actually safe?"** (final fix wave.)
   `Role::Case = 0.05` sits under the documented `[0.15, 0.96]` floor. The
   question is numeric and the layer holds every number involved — and
   still could not answer it, because the answer depends on the transfer
   function between a Rust constant and a sampled texel. It was settled by
   capturing a real web export and reading the G-byte histogram: the channel
   round-trips essentially linearly (`byte ≈ 255 × label`), so the
   Case↔Floor gap arrives at ≈0.094, above the 0.08 crease floor. A
   measurement, not an argument — and the measurement contradicted the
   platform research the spec was built on, which had predicted crushing
   below ≈0.027 and distortion below ≈0.15. No sRGB-shaped transfer appears
   anywhere in the web chain.

## The hole this campaign actually discovered

`explain_ray` was already known not to be a shader oracle: it reports what
Rust believes, and no gate asserts that the hand-transliterated GLSL still
agrees with `rust/src/sight.rs`. **The rewrite proved that this is not a
property of `explain_ray`. It is a property of the layer.**

The new law's guard, `coplanar_label_faults`, was designed as the standing
postcondition: no same-facing coplanar overlapping face pair may carry
unequal labels, on any plane, ever. It is pinned to zero on the shipped map
and reads as the campaign's safety proof. The final review showed it **cannot
fail**: the merge pass unions exactly the pairs the predicate flags, the
paint pass writes one label per class into the same census, and
`explain_oids` feeds those same faces and labels back to the same predicate.
Three of one lens's stronger claims about this were refuted — the bake *is*
pinned, separately, by a test that reads CUSTOM0 back off two junctioned
meshes — but the shape of the finding survived: **a postcondition computed
from the data structure the law wrote is an assertion about arithmetic, not
about the program.**

That is the generalisable lesson, and it is cheap to restate as a rule:

> A structured invariant is only evidence if something *other than the code
> under test* produced the data it reads. Census the artifact, not the
> intermediate.

The same rule explains why the campaign's one genuinely load-bearing gate is
the mesh-reading junction test and the web G readback — both read bytes the
law did not write — and why `faults == []`, which reads bytes the law did
write, proves less than its name suggests.

## When the pixel tooling itself was wrong

The most uncomfortable finding. Building the web G readback meant using
`test/web_probe.py`'s PNG decoder, and that decoder had been quietly broken:

- It assumed 4 bytes per pixel, but Chrome returns **colour type 2** (RGB,
  no alpha) for this always-opaque canvas, so it had been misreading every
  row.
- It polled `#status` for `"hidden"`, which is also the element's pre-load
  CSS default — identical to its real completion state — so it raced every
  fresh navigation.
- Then, after those were fixed, it turned out to assume PNG filter type 0 on
  every scanline. A genuine Chrome capture from this very gate uses **filter
  3 (Average)**. Real scanline defiltering had to be written.

None of that was caught for as long as it existed, because the only
assertion riding on the decode was "are at least 40 of 184,320 pixels lit" —
a bar so low that corrupted bytes cleared it. The pixel layer was not merely
absent; the small amount of it that existed was wrong and green.

The fix now carries an 11-fixture self-test (all five filter types, three
Paeth branch-winners plus the canonical `a==b==c` tie, row-0 and column-0
edges, 3- and 4-channel images, mixed-per-row, and the invalid-byte raise),
wired as a preflight in `test/web_smoke.sh` before Chrome launches — because
nothing in `ci/pipeline.sh` otherwise executes a line of `test/*.py`.

## Gate holes found while fighting

Both belong on [Engineering — Build, Test, Deploy](Engineering-Build-Test-Deploy)
as hazards; recorded here because they were found by this work.

- **A GDScript parse error prints `No test cases found, abort test run!` and
  exits 0.** The trigger here was `float(dict["key"])` — a Variant into a
  typed constructor, a warning-as-error. Neither `gdlint` nor `--import`
  catches it. What does: `load("res://tests/<suite>.gd")` from a
  `godot --headless -s` probe.
- **`cargo build` (without `--release`) does not update the artifact
  `unseeing.gdextension` loads.** A mutation check that skips
  `cargo build --release` silently tests stale code and reports green.

## Where this leaves the layer

Unchanged and correct: reach for structured state first. On the questions it
covers — what touches what, what shares a class, which rule fired, would
these two ever fight — it is faster than a frame and it does not lie.

What the campaign says to build next, in order:

1. **The pixel oracle, for real.** It was performed by hand three times in
   this campaign (Task 8's GPU probe, Task 12's junction RLE, the fix wave's
   G-byte histogram) and committed as a gate zero times. Every one of those
   answered a question no structured surface could. The RLE-across-a-strip
   form is a good primitive: it is a compact, diffable, machine-readable
   observation of pixels — structured output *about* the frame, which is the
   doctrine, not a violation of it.
2. **A bake census, distinct from the class census.** Read labels back off
   the meshes and compare against what the colouring intended. That closes
   the tautology without weakening the invariant.
3. **A "does it look right" answer, or an honest admission there is none.**
   The column-roundness question from Task 5 is still open, and no planned
   stage covers it. That may be the correct answer — some questions belong
   to a human eye — but it should be written down as a boundary rather than
   left as a hole people keep walking into.
