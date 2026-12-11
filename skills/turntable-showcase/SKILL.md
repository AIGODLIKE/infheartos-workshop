---
name: turntable-showcase
description: Builds a looping 360-degree turntable around an existing product or character, with a stable camera, studio lighting and render settings for a seamless animation. Use when the user asks for a turntable, a spin video, a 360 view or a looping showcase.
compatibility: Blender 4.2+ with InfHeartOS built-in scene tools (run_python, screenshots, render_thumbnail_to_path)
metadata:
  display_name: Turntable showcase
  short_description: Rig a looping 360° turntable for a product or character
  author: InfHeartOS
  category: rendering
  version: 1.0.0
---

# Turntable Showcase

Present the subject on a seamless 360-degree loop without changing the subject itself.

## Workflow

1. Inspect the subject:
   - Find the objects that make up the subject, their combined bounding box and the current frame range.
   - Note existing cameras, lights and the render engine so you can leave them untouched or reuse them.
2. Build the rig non-destructively:
   - Create a collection named `Turntable`.
   - Add a pivot empty at the bottom center of the subject's bounds. Parent the camera to it and rotate the
     pivot, so the subject keeps its own transforms. Rotate the subject instead only when the user asks for
     static reflections on a moving object.
   - Keyframe the pivot's Z rotation from 0 to 360 degrees and set both keys to linear interpolation, so the
     loop has no ease-in or pause.
   - Put the 360-degree key one frame after the last rendered frame, so the first and last frames do not repeat.
3. Frame the camera:
   - Use a 50-85 mm focal length and place the camera so the subject fills about 70% of the frame height at
     every angle; check the widest side of the bounds.
   - Tilt down slightly (5-15 degrees) unless the user wants an eye-level view.
4. Light it:
   - Use a key, fill and rim light in the `Turntable` collection, or a soft HDRI.
   - Add a ground plane with a shadow catcher or a neutral backdrop when the subject needs to sit on something.
5. Set the output:
   - Default to 120 frames at 30 fps (4 seconds) unless the user gives a length.
   - Choose a square or 16:9 resolution that suits the delivery and use the output path the user asks for.
6. Check before rendering:
   - Render preview frames at 0%, 25%, 50% and 75% of the range and show them to the user.
   - Start a full animation render only after the user confirms, and say how many frames it will take.

## Rules

- Never apply transforms, modifiers or materials on the subject for the turntable.
- Keep everything you add inside the `Turntable` collection so the user can remove it in one step.
- If the subject is rigged or animated, never parent the armature; rotate the camera pivot around it.
