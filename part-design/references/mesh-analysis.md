# Mesh analysis

Recipes for measuring source geometry yourself before designing against it.

## Setup
```bash
pip install trimesh manifold3d numpy-stl --break-system-packages -q
```

## Bambu/MakerWorld 3MF structure
A .3mf is a zip. After `unzip -o file.3mf -d extracted`:
- `3D/3dmodel.model` — top-level XML: `<object>` entries with `<component p:path=...>` pointing to per-object files
- `3D/Objects/object_N.model` — actual vertex/triangle data
- `Metadata/model_settings.config` — maps human-readable object names to part ids:
  `<object id="N"><metadata key="name" value="Some Part.stl"/><part id="M">`

Recipe: build name→(file,part-id) map from model_settings.config + 3dmodel.model, then regex the vertices out of the object file:
```python
verts = re.findall(r'<vertex x="([^"]+)" y="([^"]+)" z="([^"]+)"', block)
```
Bounding boxes from min/max. For real measurement (mating profiles, wall positions), write the mesh to STL and load with trimesh:
- cross-sections: `mesh.section(plane_origin=..., plane_normal=...)`
- width-vs-position sweeps to find true interface dims under flanges/chamfers

## Rendering for approval gates
```python
import trimesh, numpy as np
from mpl_toolkits.mplot3d.art3d import Poly3DCollection
solid = trimesh.boolean.difference([body, pocket])   # needs manifold3d
ax.add_collection3d(Poly3DCollection(solid.triangles, facecolor='#3a3a3a'))
ax.add_collection3d(Poly3DCollection(ghost.triangles, alpha=0.45))  # device ghost
```
Always pair a 3D view with a dimensioned 2D cross-section (matplotlib patches + annotations) — decisions get made on the section, vibes on the 3D.

## Verification checks (demand them from the implementer, or run them yourself on an uploaded STL)
- watertight / single body / non-manifold edge count
- envelope vs expected
- overhang scan: face normals vs 45°-from-vertical threshold, report total steep area and locations (distinguish inherited stock geometry from newly-introduced)
- seam coverage between adjacent boolean cuts: sample points in the union region, point-in-mesh test — slivers hide where fillets meet buffers
- ray-cast port access: cast along the port axis *in its true orientation* (leaning device ⇒ axis tilts with it) with a clearance envelope for the plug body; start rays outside the solid
