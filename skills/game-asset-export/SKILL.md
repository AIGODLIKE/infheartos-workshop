---
name: game-asset-export
description: Prepares selected Blender objects for game engines and exports them as FBX or glTF, checking scale, pivots, naming, transforms, UVs, materials and triangle counts first. Use when the user wants to export an asset to Unity, Unreal, Godot or another engine, or asks for a clean FBX or glTF.
compatibility: Blender 4.2+ with InfHeartOS built-in scene tools (run_python, screenshots)
metadata:
  display_name: Game asset export
  short_description: Check and export clean FBX or glTF files for game engines
  author: InfHeartOS
  category: export
  version: 1.0.0
---

# Game Asset Export

Deliver assets that import into the target engine at the right size, orientation and pivot.

## Workflow

1. Ask for the target when it is unknown: engine, format (FBX for Unity and Unreal, glTF for Godot and the web)
   and the output folder.
2. Audit the selection and report the findings before changing anything:
   - Unit scale and object dimensions in meters.
   - Unapplied rotation or scale, negative scale and flipped normals.
   - Origin placement: usually bottom center for props and at the feet for characters.
   - Names: no spaces or duplicates; follow the user's prefix convention if there is one (for example `SM_`).
   - A UV map on every mesh, and a non-overlapping second UV map where the engine needs lightmaps.
   - Material count per object, whether image textures are packed or reachable, and triangle count per object.
3. Fix only what the user approves:
   - Applying rotation and scale changes the objects, so confirm first.
   - Move origins without moving the geometry in world space.
4. Export:
   - FBX for Unreal: scale 1.0, forward -Y, up Z, apply unit and transform, face smoothing, no leaf bones.
   - FBX for Unity: apply transform, forward -Z, up Y.
   - glTF: selected objects only, apply modifiers, include materials, binary `.glb` unless the user wants
     separate files.
   - Include the armature and animations only when they are part of the asset.
5. Report each exported file with its path, object count and triangle count.

## Rules

- Never overwrite an existing export file without asking.
- Do not decimate, merge or remesh as part of an export unless the user asks for it.
