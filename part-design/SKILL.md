---
name: part-design
description: Workflow for designing and remixing 3D-printed parts (holders, docks, mounts, brackets, adapters, inserts) with Claude — measure the real device, pick the print orientation first, approve renders before modeling, check the mesh before printing, and fix fit from photos. Use when the user wants to design, remix or modify a printable part, fit a device into an existing print, analyze an STL/3MF, or iterate on a printed prototype that doesn't fit.
---

# Part Design

A workflow for designing 3D-printed parts with Claude. It was refined over many real parts that took 3–14 revisions each — every rule below exists because skipping it cost a print.

The big idea: **words-to-CAD fails without visual checkpoints.** Two people (or a person and a model) can agree on a description and picture two different parts. Renders catch that for free; prints catch it for filament and an hour.

## Before you start

- Ask for (or read from the project) the **printer, nozzle, material and bed size**. Don't assume.
- Work in a parametric source the user can keep: **OpenSCAD** (preferred) or Python (trimesh/manifold3d/CadQuery). Every fit number is a named parameter with a comment saying where it came from.
- Tools in a sandbox: `pip install trimesh manifold3d shapely rtree numpy matplotlib`; OpenSCAD via your package manager (`apt-get install -y openscad`).

## The core loop

```
(License check) → Measure the real device → PICK THE PRINT ORIENTATION → Concept render (approve)
→ Model → Render gate (approve) → Pre-print check → Coupon of the risky feature → Full print
→ Physical feedback → Diagnose → Parameter change → back to the render gate
```

Two approval gates, both visual: the **concept render** before any modeling, and the **model render** before any STL is exported. Never skip either.

## Phase 1: Before designing anything

**License first (remixes).** Read the source model's license before any design talk. "No derivatives" (CC-*-ND and similar) means you may at most read measurements off it as facts, never reuse its geometry. Some platforms require remixes to stay on that platform, with attribution.

**Measure the real device, especially the mating interface.** Get caliper numbers for every surface the print touches: keyholes, slots, posts, rails, ports and keep-outs. Note which faces have ports, where they start, and the plug clearance *in the actual mounting orientation* (a straight-down measurement doesn't transfer to an angled exit). Port faces constrain wall heights; blank faces are free real estate.

- **Flatbed scans work well** for outlines: note the dpi (300 dpi = 11.81 px/mm), threshold, take the largest blob, and measure widths row by row (cords and glossy stripes inflate bounding boxes). A dark tool on a dark lid is only good to about ±3 mm: fine for a taper, not for a fit.
- **Tools are rarely simple cylinders.** Many have a shallow cone at the nose; a bore matching the taper seats far better than a funnel that touches on one ring.

**Never take a mating dimension from someone else's model.** It was made for their device and their printer. Use reference models for spacing and ideas; confirm every fit number on the real part. For a keyhole ask: hole diameter, slot width, overall length, depth behind the face, wall thickness.

**Photos beat descriptions.** A photo of the device held against the existing part is the requirements document. If words and a photo conflict, trust the photo and re-confirm. Photograph labels and markings: they often state the spacing.

**Reuse proven features** (your own library of profiles and clearances) before re-deriving them, but never cite a previous design as proof something prints unless that version was actually printed.

**Measure source meshes yourself** (remixes): unzip the 3MF, map object names to parts, and compute real extents (`references/mesh-analysis.md`). A bounding box is not a mating interface: the envelope includes flanges, chamfers and tapers.

## Phase 1b: Pick the print orientation BEFORE drawing walls

Decide the orientation first, write it at the top of the source, and shape every wall for it. Choosing it after the walls are drawn is the most common cause of long revision chains.

- **Every wall perpendicular to the print axis that spans a cavity is a flat ceiling in mid-air.** Short bridges print; long ones (say 50 mm+) fail. Notching a bridge only makes cantilevers.
- **A cylinder lying on its side** needs 45° chamfers down to a *supported* foot, and a bore needs any slot on its ceiling side to open to air (a slot that dead-ends inside a wall is a ceiling).
- **Printing "as hung" (floor down)** usually turns everything into simple vertical extrusions: rectangular trays, vertical bores, no wedges. The cost may be a small support under a hook tip. It is often the lightest and fastest option.
- Faces at exactly 45° print rough at coarse layer heights; design cosmetic overhangs to ≤40°.

## Phase 2: Concept before model

Render the proposed geometry in chat (trimesh + matplotlib) with the device as a translucent **ghost** block: at least an iso view and a dimensioned 2D section. Get explicit approval of the *shape* before modeling. If the reaction is "that's not what I meant", iterate the render: renders take minutes, prints take hours.

Run placement and stability math too (tip margins, center of gravity with lean angles, clearances, footprint vs spacing). A 10-line Python sweep answers it definitively. Present the trade-off, recommend, and let the user pick. The printed part's own mass is ballast; don't model it as weightless. When the user asks "why does it need X?", the honest answer is usually a constraint chosen earlier (orientation, mount length): name it and offer the design without it.

## Phase 3: Modeling

- Every fit number is a named parameter with its source in a comment ("measured, calipers"), plus `assert()`s that encode the fit rules (head fits the hole with margin, post shorter than the recess, part fits the bed, a mount spans the load).
- Export to `stl/` with the revision in the name; move superseded STLs aside so stale files never get sliced.
- A **concept change gets a new source file**: don't mutate a proven file into a different architecture.
- Log each revision in a README in a few lines: the trigger (print failure, new measurement, decision), what changed, the new numbers, and dead ends with why.
- For a two-agent setup (one designs, one builds), write a spec first: `references/spec-template.md`.

## Phase 4: Pre-print check (every first print of a new revision)

Check the **actual mesh**, in print orientation, not the parameters:

- **Mating fits:** each fit feature's real extents vs the measured interface, with clearance. Starting points: 0.25 mm per side (PLA), +0.1 for PETG, ≥0.4 mm on hole diameters. Read them off the mesh's faces.
- **Thin walls:** minimum wall after chamfers and lead-ins are subtracted.
- **Ceilings and overhangs:** list every downward face past 45° with its area and span, grouped by height. A large flat patch at mid-height is a bridge about to fail; tiny edge specks are noise. Report the longest span.
- **Floating islands:** slice layer by layer and flag any polygon that doesn't touch the layer below. Project every slice into one **fixed** XY frame, or everything looks like it floats.
- **Fusion:** count bodies (`mesh.split`), and count again with the mounting plate cut off: if a feature only connects through the plate, it isn't really attached.
- **Collisions:** boolean-intersect the part with the ghost device in its real pose; expect zero volume.
- **Bed and supports:** fits the bed; supports only where intended. After slicing, check where supports actually went.
- **Coupon the riskiest feature, at full length** if it's long (a short coupon of a long slot doesn't test sliding). Include the real mounting interface. Make sure the coupon stands on the bed.

Deliver a print-ready project file with the coupon on its own plate when your slicer supports it, and say whether supports should be on or off (slicers often remember the last setting).

## Phase 5: Reviewing an implementer's work (two-agent mode)

- Did it **stop at the render gate**? If it exported without approval, render the STL yourself before anyone slices.
- Did it report the **numbers** (final values, margins), not just "checks pass"?
- Did it verify the **actual mesh** rather than the intended parameters? Bugs cluster at feature boundaries: chamfers flaring past edges, tapers ending at the wrong reference, slivers between adjacent cuts.
- Pushback with numbers is a gift: one of your assumptions is wrong.

## Phase 6: Physical feedback loop

Feedback arrives as photos and complaints ("wobbly", "won't go in", "what's this lip"). Diagnose before changing anything:

- Which *feature* does the complaint map to? Parameter change, or concept change (back to Phase 2)?
- Is the printed part the current geometry, or a stale STL?
- "Won't go in": compare the mesh's real feature extents with the measured interface before touching clearances; ask for missing caliper numbers in one short list.
- **Spaghetti photo:** find the print height where it started, map it to the feature at that height, then run the ceiling and island scans on that STL. They will name the culprit.
- Know the constraint budget. When one direction is maxed out, change another (can't sink deeper → raise walls; walls capped by ports → change the lean).
- Batch accumulated changes into one revision rather than dribbling them.

## Quick reference

- Ghost renders: device as a box, boolean-subtract pockets, `Poly3DCollection` for 3D, annotated 2D sections for decisions. For a tool holster, build the tool from its scan profile with `rotate_extrude`.
- Leaning parts: footprint = `depth·cos(θ) + thickness·sin(θ)`; floor swing across a tilted pocket = `width·sin(θ)`.
- Elephant's foot pinches pocket floors: suspect the first layer before clearances.
- Upright posts: give heads a 45° underside; cut the V flat if it would overrun the hole.
- Cylinder on its side: `hull(circle, flat of half-width R·tan(22.5°))` leaves the flat at exactly 45°.
- 45° tangent chamfers from a flat foot of width w to a circle of radius R: axis at `R·√2 − w/2` above the foot (general: `R/sin φ − (w/2)/tan φ`).
- `references/mesh-analysis.md`: parsing 3MF/STL geometry, render recipes, mesh checks
- `references/spec-template.md`: spec skeleton for a two-agent workflow
