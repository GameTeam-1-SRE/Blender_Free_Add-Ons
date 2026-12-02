# Changelog

## 0.9.2 — Complete source-footprint traversal
- Restrict topology unfolding to faces intersecting the unfolded source decal footprint.
- Resolve alternate paths on closed meshes by preferring the candidate transform with greatest footprint overlap.
- Avoid locking side faces to a transform reached through a route outside the decal's local coverage region.

## 0.9.1 — Topology-following bevel wrap
- Conform the generated decal to connected target faces by unfolding adjacent polygons, clipping to the source footprint, and folding the patches back.
- Follow target quads, triangles and bevel support loops rather than spanning bevels with a broad n-gon.
- Carry source-local UV coordinates through the unfold/fold mapping.

## 0.9.0 — UV and material workflow
- Inherit materials independently from each source decal.
- Preserve source UV coordinates where available; use Blender Smart UV Project as a fallback when the source has no active UV map.
- Expose per-decal material selection in the Decal Manager.
