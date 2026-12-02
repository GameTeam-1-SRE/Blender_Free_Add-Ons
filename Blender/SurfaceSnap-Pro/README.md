# SurfaceSnap Pro v0.9.2

**Topology-aware decal projection for Blender 5.x**

SurfaceSnap Pro projects decal meshes onto target surfaces and can conform the generated geometry to connected target topology, including bevel strips and adjacent side faces.

## v0.9.2 highlights
- Traverse adjacent target faces whose unfolded polygons overlap the source decal footprint.
- Prefer the unfolding route with the greatest source-footprint overlap when a face is reachable through multiple paths.
- Avoid selecting an alternate route around the back of a closed mesh before the local bevel-to-side path.
- Preserve the source-footprint coverage intent across top, bevel strips and adjacent side faces.

## Features carried forward
- Nearest-surface and source-normal projection modes.
- Adaptive projection refinement for curved surfaces.
- Topology-aware corner/bevel wrapping.
- Multiple source decals can be processed with independent material assignments.
- Source UV coordinate transfer; Blender Smart UV Project is the fallback when the source has no UV map.
- Optional Boolean difference/cutter workflow.

## Download and install
**The v0.9.2 binary ZIP has not yet been attached to a GitHub Release.** The package is syntax-validated and ready for release upload; publish `SurfaceSnapPro_Blender5_v0.9.2_CompleteFootprintTopology.zip` as a GitHub Release asset before sharing this page as an installation link.

Once the ZIP is attached to the release:
1. Download the ZIP asset.
2. In Blender, open **Edit → Preferences → Add-ons → Install from Disk** (wording may vary by Blender version).
3. Select the ZIP, enable **SurfaceSnap Pro**, and open the 3D Viewport sidebar to find the SurfaceSnap panel.

## Basic workflow
1. Prepare one or more source decal meshes and assign each its own Blender material.
2. Select the source decal(s) and target mesh; set the target in the add-on panel as needed.
3. Configure projection method, detection distance, adaptive refinement and surface offset.
4. Keep topology-aware wrapping enabled for bevel/corner conforming, then run the snap operation.
5. Inspect the generated decals and their UV/material assignments.

## Compatibility and validation
- Declared minimum Blender version: 5.0.0.
- Intended for Blender 5.x; package target is Blender 5.3.
- All Python modules in the supplied ZIP pass Python syntax parsing. A live Blender 5.3 runtime/UI test has not been performed in this environment, so confirm operator context and visual results in Blender before production use.

## Package contents
The v0.9.2 ZIP contains the `SurfaceSnapPro` add-on package with its `core`, `operators`, and `ui` modules, plus a README and changelog.

## License
No explicit license file was included in the supplied v0.9.2 package. Please add a license before treating the source as formally open-source or redistributing it under a specific license.
