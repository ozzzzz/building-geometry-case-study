# Design note

Written before the implementation, as a proposal. Where the build taught me
something different I'll true this up and say so.

## TL;DR

A massing **checker**, not an optimizer, for the early feasibility question on a
plot. Two solver moves only: shrink-to-coverage, pick-floors-to-GFA. Everything
else stays the user's move.

- **Spine**: stateless compute + a saved tree of `(constraints, brief, result)`
  options, branched per site.
- **Geometry**: shapely negative-buffer inset, mitre join, validity-checked.
  Largest piece massed, the rest flagged unused.
- **Storage**: Postgres, `jsonb` snapshots, adjacency-list tree.
- **Out**: polygon drawing, auth, real zoning rules (see roadmap).

## Problem interpretation

Massing is the first feasibility question about a plot: how much building do
the rules allow, and roughly what does it look like. I read the task as an
exploration tool, not an optimizer. The loop I'm building for is: pick a site,
move the constraints, watch the volume and the numbers react, and when a
result is worth keeping, save it and branch variations from it.

The algorithm is a checker with two small solver moves. It reports violations
rather than searching the design space, except where the fix is cheap and
obviously right. When the setback footprint still breaks the coverage cap, it
insets further until coverage holds (footprint area is monotone in inset
distance, so bisection settles it in a few steps). When a GFA target is set,
it picks the floor count that meets the target instead of always building to
the height cap. Anything smarter is roadmap.

One building per site. Splits keep every piece and mass the largest (see
Algorithm). Multi-building is a real direction the README names, but it
multiplies the schema, the UI and the comparisons without adding signal to a
prototype.

Deliberately out: polygon drawing, auth, editing saved options, real zoning
rules. The last one gets the roadmap section because it's the interesting part.

## Domain model

Four types, plain pydantic, no ORM (as the scaffold intends).

- `Site`: a named planar polygon, metres, no CRS. Immutable once created. A
  changed boundary is a new site, not a rewrite of the ground under existing
  options.
- `Constraints`, the regulatory caps: `setback_m`, `floor_to_floor_m`,
  `max_height_m`, `max_floors`, `site_coverage_ratio`, `far`. Floor-to-floor is
  required, every cap is optional, a missing cap means unconstrained in that
  direction.
- `Brief`, the client's ask: `gfa_target_m2`, optional.
- `MassingResult`: buildable pieces, effective setback, floor count, height,
  metrics (footprint area, GFA, coverage, FAR), two-verdict status, warnings.

`Constraints` and `Brief` answer to different masters. FAR is a cap and belongs
with the regulations (BauNVO section 20's GFZ, while section 19's GRZ is the
coverage ratio). The GFA target is a goal and does not. Keeping them apart
makes failed options legible. A massing can be code-compliant and still miss
the brief.

An option is a saved `(constraints, brief, result)` triple attached to a site,
with an optional parent. The `constraints` live on the option because the
questions this tool answers ("what if the setback were smaller") are constraint
edits. Forma gives each proposal its own design parameters over shared site
context. TestFit does the same with schemes on a site. Two tables:

    sites
      id          uuid, pk
      name        text
      polygon     jsonb, closed ring of [x, y] in metres
      created_at  timestamptz

    options
      id                 uuid, pk
      site_id            uuid, fk -> sites
      parent_id          uuid, nullable fk -> options, null = root, cascade
      name               text
      constraints        jsonb, the full set, not a delta from the parent
      brief              jsonb
      result             jsonb, pieces + metrics + status + warnings
      algorithm_version  int
      created_at         timestamptz

      index (site_id), index (parent_id)

Deleting an option removes its descendants, hence the cascade on `parent_id`.
The tree is an adjacency list because trees here are tens of nodes, fetched
whole per site in one query and built client-side. `ltree` and closure tables solve
read patterns this tool doesn't have.

Each option stores the full constraint set and result. Deltas would make
lineage explicit, but every read then walks to the root and one bad node
corrupts a subtree. Snapshots stay self-contained, and the parent diff is
computable for display. Results are stored, not recomputed on read, so a
comparison an architect made last week still shows the numbers they saw. When the
algorithm changes, `algorithm_version` is the honest marker that those stored
numbers are stale.

Constraints and briefs are `jsonb` rather than columns because planning rules
don't age like a neat relational schema. Every state building code adds its
own variants on the same themes. Geometry is `jsonb` too, not PostGIS. There are
no spatial queries here, only storage and retrieval, and PostGIS buys nothing
for the cost of a fatter image and an extension migration. The moment we query
sites by location or overlap, that flips.

Migrations are dbmate from day one, raw SQL files with up/down steps (one file
per migration). Not Alembic, because Alembic earns its keep through SQLAlchemy
model autogeneration and this codebase deliberately has no SQLAlchemy. The
Python-native raw-SQL option is yoyo, but its last release was August 2024 and
it's a single-maintainer project gone quiet — not something to pin the schema
lifecycle to. dbmate is the same idea (ordered, tracked, plain SQL, each
migration atomic) and actively maintained. The cost is a Go binary, but we never
import it: it runs as a one-shot compose step that gates the backend, so nothing
non-Python leaks into the application image.

## Algorithm

The pipeline is linear: validate, inset, check the plate is usable, resolve
coverage, stack floors, read off metrics.

### Validation

Validation normalizes what has exactly one honest fix and rejects what
doesn't. Points are assumed to arrive in boundary order, since a scrambled
point set has no single correct parcel to recover.

Normalized silently:

- wrong winding
- an unclosed ring
- duplicate points

Rejected as 422:

- a self-intersecting boundary, with shapely's `explain_validity` message.
  `make_valid` resolves a bowtie by choosing which lobe is the plot, and a tool
  that quietly redraws a legal boundary is worse than one that says no
- out-of-order points that cross themselves, the same case
- degenerate input, under three distinct points

### Inset

The inset is erosion of the polygon by a disk of radius `setback_m`, which is
exactly shapely's negative buffer. I'm not writing the offset by hand: robust
polygon offsetting is hard, naive edge-offsetting self-intersects, collapses
and splits precisely on the cases the sample data ships (reflex corners on the
L, split and collapse on the notched plot), so I lean on the library's
implementation. I use a mitre join: the exact erosion puts an arc at every
reflex corner, mitre approximates it with straight segments and cuts slightly
more than required there. Conservative is the right direction for a legal
envelope, and footprints stay polygonal. I treat the buffer output as
untrusted, so the mitre limit is bounded and the result is validity-checked
before anything downstream trusts it.

### Plate check

The buffer's output classifies itself:

- empty, or under 1 m2, means collapsed (exact-zero is the wrong test in
  floating point)
- a `MultiPolygon` means split, so keep every piece, mass the largest, flag the
  rest
- a footprint too narrow to use fails the plate check. A long sliver passes an
  area test but holds no usable plate, so the widest plate it holds (twice
  shapely's `maximum_inscribed_circle` radius) must clear `MIN_PLATE_SPAN_M`, an
  engineering constant (default 3 m, not a regulatory cap, so it stays out of
  the domain model)

### Coverage

If footprint area exceeds ratio times site area, bisect on extra inset
distance until it fits (tolerance 0.01 m) and report the effective setback used.

### Floors and GFA

The regulatory count is the least ceiling the present caps impose, each
rounded down:

- height: `max_height_m / floor_to_floor_m`
- explicit: `max_floors`
- FAR: `far * site_area / footprint_area`

An absent cap imposes no ceiling, so a `max_floors`-only or `far`-only request is
as well defined as one with a height. The GFA target, when set, then adjusts
that count:

- if reachable, lower to the smallest count meeting the target and report the
  overshoot
- if unreachable, keep the count and report the shortfall
- if no height-bounding cap is set (`max_height_m`, `max_floors`, or `far`), return
  a 422. The regulatory count is unbounded and a goal cannot stand in for a cap

GFA is floors times footprint area. This is a deliberate simplification of the
legal Geschossflaeche, whose counting rules for basements, attics and balconies
wait for real zoning.

### Feasibility

Feasibility is two verdicts. Code compliance says at least one floor stands on
a usable footprint inside every cap. Brief satisfaction says the GFA target
was met. The target is a goal, the caps are law, and the two failures mean
different things in the tree, so the result never blends them into one flag.

## API contract

Compute is stateless, saving is deliberate. The architect's loop is
tweak-look-keep, and slider drags shouldn't write rows. The frontend calls
compute on every (debounced) change and only an explicit save persists.

    GET    /api/v1/sites                list sites (samples seeded by migration)
    POST   /api/v1/sites                create a site from pasted coordinates
    POST   /api/v1/massing/compute      site_id + constraints + brief, no writes
    POST   /api/v1/sites/{id}/options   save an option, parent_id in body branches
    GET    /api/v1/sites/{id}/options   whole tree, flat list with parent_id
    GET    /api/v1/options/{id}         one option
    DELETE /api/v1/options/{id}         remove the option and its descendants

Root and branch are the same operation, creating an option in the site's
collection, so they share one endpoint and `parent_id` is just a field. The
server checks in the create transaction that the parent belongs to the same
site. A plain self-referential fk cannot see `site_id`, and the composite-key
workaround is not worth it here. Saves carry `constraints` and `brief`, not
`result`. The server recomputes before persisting, so every snapshot in the
tree is something the backend produced, never client-asserted. Branching:

    POST /api/v1/sites/c1.../options
    {
      "name": "tighter setback",
      "parent_id": "3f...",
      "constraints": { ...full set, "setback_m": 5 },
      "brief": { "gfa_target_m2": 3000 }
    }

    201
    {
      "id": "9a...",
      "parent_id": "3f...",
      "site_id": "c1...",
      "constraints": { ... },
      "brief": { ... },
      "result": {
        "pieces": [ ... ],
        "floors": 6,
        "effective_setback_m": 5,
        "height_m": 21,
        "metrics": { "gfa_m2": 3120, ... },
        "status": { "code": "compliant", "brief": "met" },
        "warnings": [ ... ]
      },
      "algorithm_version": 1
    }

A failed massing is a 200 with the failing rule named. It's a valid domain
answer the UI must render, and it's saveable on purpose. "We tried setback 12
and it collapsed the footprint" is a decision worth keeping in the tree.
TestFit treats zoning the same way, a pass/fail rating on a kept scheme rather
than a gate on keeping it. 4xx is reserved for malformed input.

## Visualization

### Layout

The tree sits left because it is navigation. Structure belongs where the eye
starts. The center is one viewport that toggles between plan and volume. The
right rail is the properties side, where the metrics read out and an option is
saved:
![Wireframe](img/wireframe.excalidraw.svg)

This wireframe is the intended prototype shape, not a frozen UI spec. The
implementation should keep the layout logic and workflows, but it can adjust
labels, densities, and controls where the live behavior reads better.

### Plan and volume

The plan is SVG and the surface the work happens on. The 2D truth (site
outline, massed footprint, ghosted unused pieces) is where splits, collapses
and coverage are legible, and it's plain JSX with no dependencies. It's also
where future interaction (drawing, per-edge setbacks) will live. The volume is a
three.js viewport (react-three-fiber) that extrudes the footprint by the
building height with floor lines and orbit controls, and nothing else. A massing
tool that never shows a volume undersells the domain. The 3D stays display-only,
polish time goes to the plan.

### Toggle, not split

A toggle rather than a stacked split. Stacking shrank the plan and pushed the
volume below the fold, and the plan is where the work happens. Switching hands
the active view the whole canvas rather than splitting it into two half-height
panes. It also leaves room to grow. Once the volume becomes a place to explore
more than one building and the surrounding site, it already owns a full canvas
and its own camera, where a fixed corner inset never could.

### Tree and saving

The tree renders as an indented list of rows, not a node-and-edge picture,
because comparing siblings is the actual job and a row of numbers does it
better. Clicking a row loads that option everywhere, so a branch starts from
the parent's inputs and the user edits the difference, not a blank form.

Saving sits at the foot of the right rail, under the constraints it commits and
below the metrics and warnings, so the feasibility of what you are about to
keep is already in view. It stays unpinned on purpose. You reach it by passing
the warnings rather than from a button floating over them. It stores the
current edits as a branch of the loaded option, or as a new root when no option
is loaded. It never rewrites the loaded option in place. Dead branches render
distinctly and stay. An explored dead end is information.

### Compare

Two options compare in place, B's footprint overlaid on A's rather than
side-by-side panes, because every option shares one site and coordinate frame
and superimposed footprints read as a geometric delta. The right rail shows
raw A and B values plus the constraint fields that differ, no computed deltas:
four metrics a few characters apart don't earn a third column. Forma ships
comparison as a core surface and the tree exists to compare siblings, so v1
carries this much. It needs no backend. It reads two saved snapshots.

### Frontend

Frontend stays plain JS, as the scaffold ships it. Sites come from the seeded
samples plus a new-site dialog taking pasted raw coordinates, and previews run
against the created site's id. Site-first keeps boundary validation at one
door. Drawing input leads the roadmap instead of shipping in v1. An editor is a
scope sink with its own UX problems, and the rubric doesn't weight it.

## Testing

The three sample sites are golden fixtures. Rectangle is the happy path,
l-shaped exercises the inset around a reflex corner, notched covers split and
collapse. Tests pin footprint area, floor count, GFA and status against
hand-checked values. Four invariants hold for every computed massing and
double as the design's contract:

- the footprint stays within the site
- GFA equals footprint area times floor count
- coverage never exceeds the cap
- a failed result names the rule that failed

Alongside the geometry, a small API and persistence suite against the compose
Postgres covers the decision tree the brief weights:

- compute writes nothing
- a root option saves, and a child saves
- a parent from another site is rejected
- the whole tree comes back as a flat list
- deleting an option takes its descendants

That core, plus the CI Postgres
service to run it (the test job currently runs without a database), is the
committed plan. One stretch item builds on it if time allows: hand-written
edge-case tests for the geometry's thin margins, skinny slivers and
near-collapse setbacks where the buffer misbehaves. No browser automation in v1. Frontend
confidence comes from the API contract tests, `npm run build`, and a manual smoke
of load, edit, save-child, and compare. The same hours buy more confidence in
the geometry.

## Assumptions & trade-offs

- **Uniform setback on all edges.** Real setbacks differ per edge (street vs
  side). Per-edge needs a straight-skeleton offset, named in the roadmap.
- **All floor plates identical**, so a massing is footprint + floor count +
  floor-to-floor and the 3D is derived. Stepped envelopes later mean a
  per-floor-plate representation, an additive schema change.
- **The massing uses the largest piece of a split.** The other pieces are
  returned and drawn, so the simplification is visible, not silent.
- **Mitre join over-restricts slightly at reflex corners.** Chosen consciously,
  conservative beats arc-handling everywhere downstream.
- **Constraint snapshots duplicate data down the tree.** Snapshots are small,
  merge semantics are not.
- **A failed massing is a saveable option.** A dead branch is a recorded
  decision, and the tree should show what was tried.
- **Deleting an option takes its descendants with it.** If recovery matters,
  audit and retention are product features, not hidden rows in a prototype.
- **No optimization.** The two solver moves (coverage shrink, GFA floor pick)
  are monotone one-liners, everything else stays the user's move.

## Edge cases

The result carries machine-readable warning codes next to the human messages,
and the UI renders the messages. Concave plots just work. Erosion doesn't care
about convexity (the L-shaped sample is a unit test, not an edge case). The two
pre-geometry rejections (a self-intersecting boundary, a constraint set with no
height-bounding cap) are covered under Algorithm. Everything else surfaces as a
code on the result:

- `footprint_collapsed`, the setback eats the plot. Failed code verdict, the
  plan view still shows the site.
- `footprint_split`, the inset splits the buildable area. Every piece is
  returned with its area, the largest massed.
- `footprint_too_narrow`, a survivor plate under `MIN_PLATE_SPAN_M`. Failed code
  verdict with the measured span.
- `coverage_reduced`, coverage shrink applied. Reports the effective
  setback.
- `gfa_unreachable`, the caps can't reach the target. A failed brief
  verdict on an otherwise compliant result, with the shortfall.
- `floors_none_fit`, floor-to-floor taller than max height. Zero floors.

## What I'd do next

In order:

1. A click-to-draw site editor on the plan canvas. Pasted coordinate JSON is a
   reviewer affordance, real boundaries come from maps or cadastral files. The
   MVP is click to place vertices, snap to a metre grid, close on the first
   point. The trap is the full editor with dragging and undo, so the first cut
   ships the MVP only.
2. Height-dependent setbacks, the German Abstandsflaechen rules: the setback
   grows with building height, 0.4H with a 3 m minimum in most states. That
   couples setback to height, the linear pipeline becomes a
   fixed-point iteration, and envelopes become stepped, which forces the
   per-floor-plate representation. This is the change the current model is
   shaped to absorb.
3. Per-edge setbacks via straight-skeleton offsetting, street vs side.
4. GeoJSON and KML import with reprojection at the boundary, computation stays
   in metres. German cadastral parcels export as GeoJSON, so this is how an
   architect gets their actual plot in.
5. Reusable constraint presets, named sets at project scope. TestFit ships
   this as zoning profiles applied across deals, the same shape works here.
6. Multiple buildings on a site, starting exactly where the largest-piece rule
   leaves the unused pieces today.
7. Context in the 3D view: neighboring buildings, terrain, sun studies. This
   turns the extrusion from a proportion check into an analysis surface, and
   it comes this late because analysis only pays once there is context to
   analyze against.
8. Structured option diffs and named versions: what changed and what it cost
   between any two nodes, and a blessed branch as the team's answer. The tree
   pays for itself through comparison.
9. GFA optimization as a real search, proposing the smallest relaxation that
   closes the gap, once there's an objective worth optimizing, not before.
