# part-design: a Claude skill for designing 3D-printed parts

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that gives Claude a proven workflow for designing and remixing 3D-printable parts: holders, docks, mounts, brackets and adapters.

Asking a model to "make me a holder for X" usually goes badly: it guesses dimensions, picks an orientation that needs supports everywhere, and you find out on the print bed. This skill makes Claude work like a careful designer:

1. **Measure the real device** (calipers, photos, flatbed scans), never trust another model's dimensions.
2. **Pick the print orientation first**, then shape the walls for it.
3. **Approve a render before modeling**, and another before exporting an STL.
4. **Check the actual mesh** before printing: fits, thin walls, bridges, floating islands, collisions.
5. **Print a coupon** of the riskiest feature, then the part.
6. **Diagnose from photos** and change parameters, not guesses.

It works best with a parametric source (OpenSCAD or Python) and a sandbox where Claude can run Python (trimesh, manifold3d, matplotlib).

## Install

**Claude apps (claude.ai / desktop):** zip the `part-design` folder (SKILL.md at the top of the zip) and upload it under Settings → Capabilities → Skills.

**Claude Code:** copy the folder into your skills directory:

```bash
git clone https://github.com/jdempsey77/claude-part-design.git
mkdir -p ~/.claude/skills && cp -r claude-part-design/part-design ~/.claude/skills/
```

Then just describe the part: "Design a wall holder for my cordless drill — here are photos and caliper measurements."

## What's inside

```
part-design/
  SKILL.md                     the workflow
  references/
    mesh-analysis.md           reading 3MF/STL geometry, render recipes, mesh checks
    spec-template.md           spec skeleton when one session designs and another builds
```

## License

MIT. See LICENSE.
