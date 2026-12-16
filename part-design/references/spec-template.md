# Spec template (two-agent mode)

Use this when one session designs (the Architect) and another builds (the Implementer, e.g. Claude Code). Save it as a markdown file in the project and point the Implementer at it.

```markdown
# Spec: <Part name> — Rev N

## Role
You are the Implementer. Build a parametric OpenSCAD model and export STL.
Locked decisions are locked — flag genuine blockers instead of working around them.
FIRST DELIVERABLE IS A RENDER, NOT AN STL: render with the ghost device, present it, STOP for approval.

## Concept (approved via rendered preview)
<one paragraph: print orientation, what holds what, where cables/ports go>

## Source body (remixes only)
<mesh name + file; preparation steps; REQUIRED: verify the actual mating profile
from the mesh before modeling — an envelope is a bounding box, not the interface>

## Device (measured)
<dimensions; port faces and keep-outs; plug clearance measured in the mounting orientation;
UNMEASURED items flagged PENDING and sized generously>

## Locked design decisions (do not re-litigate)
1. <decision + one-line rationale>

## Geometry
<each feature: dimensions and position; state the reference frame once at the top>

## Parameters (OpenSCAD, all overridable)
NAME = value;  // meaning, and the constraint or measurement that set it

## Print constraints
<printer>, <nozzle>, <material>. Orientation: <face on bed>. Support policy: <none / only under X>.
No overhang steeper than 45° from vertical unless supported.

## Workflow — STRICT
1. Verify the source interface  2. Build  3. Render + STOP for approval  4. Export + README

## Verification checklist (run on the ACTUAL mesh before the render)
- [ ] watertight, single solid   - [ ] envelope
- [ ] overhang scan ≤45° (report newly-introduced steep area separately)
- [ ] boolean-seam coverage between adjacent cuts (fillet reach vs overlap buffers)
- [ ] <feature-specific: fit clearance, port ray-cast, minimum wall>
```

The spec wins over anything said casually in the session. After any re-export, check the STL's timestamp before slicing.
