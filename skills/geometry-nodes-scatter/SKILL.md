---
name: geometry-nodes-scatter
description: Scatters rocks, plants, debris or props over a surface with an editable Geometry Nodes modifier, controlling density, scale, rotation, masks and seeds. Use when the user wants to distribute or scatter instances, populate terrain, or add vegetation or clutter procedurally.
compatibility: Blender 4.2+ with InfHeartOS built-in scene tools (run_python, screenshots)
metadata:
  display_name: Geometry Nodes scatter
  short_description: Scatter props over a surface with an editable Geometry Nodes setup
  author: InfHeartOS
  category: modeling
  version: 1.0.0
---

# Geometry Nodes Scatter

Build one reusable scatter setup the user can keep tuning, instead of placing copies by hand.

## Workflow

1. Identify the target surface and the objects to scatter. Link the scatter sources into a collection named
   `Scatter_Sources` and exclude it from renders.
2. Add a Geometry Nodes modifier named `Scatter` to the surface, or to a new object that reads the surface
   through an Object Info node when the surface must stay untouched.
3. Build the node tree:
   - Distribute Points on Faces (Poisson Disk) with Density and Distance Min exposed as modifier inputs.
   - Instance on Points from a Collection Info node for `Scatter_Sources`, with Separate Children and Pick
     Instance on.
   - Random Value nodes for Z rotation and for uniform scale between exposed Min and Max inputs.
   - Align instances to the surface normal through a factor input, so the user can blend between upright and
     surface-aligned.
   - Expose a Seed input and an optional vertex group or attribute name that masks where instances appear.
   - Join with the original geometry so the surface still renders.
4. Keep it light:
   - Start with a low density, show a viewport screenshot and ask before raising it.
   - Realize instances only when the user needs real geometry, for example for export.
5. Explain which modifier inputs change density, size variation, rotation and placement.

## Rules

- Name every exposed input clearly and order them: Density, Distance, Scale, Rotation, Alignment, Seed, Mask.
- Never delete or move the user's source objects; link them into `Scatter_Sources` instead.
