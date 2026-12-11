---
name: camera-composition
description: Places and tunes Blender cameras for strong composition, choosing focal length, distance, framing guides and depth of field together. Use when the user asks to frame a shot, set up a camera, improve composition, match a reference angle or add depth of field.
compatibility: Blender 4.2+ with InfHeartOS built-in scene tools (run_python, screenshots, render_thumbnail_to_path)
metadata:
  display_name: Camera composition
  short_description: Frame shots with focal length, guides and depth of field
  author: InfHeartOS
  category: rendering
  version: 1.0.0
---

# Camera Composition

Make the camera tell the viewer what matters in the shot.

## Workflow

1. Clarify the shot:
   - Identify the subject, the purpose (hero shot, establishing shot, detail, portrait) and the aspect ratio.
   - If the user attached a reference image, estimate its focal length, camera height and tilt.
2. Inspect the scene:
   - Read the subject's bounds, the active camera and the render resolution.
   - Capture the current camera view before changing it.
3. Choose lens and distance together:
   - Wide (16-28 mm) for environments and drama, normal (35-50 mm) for natural views, long (85-135 mm) for
     products and portraits with compressed perspective.
   - Move the camera, not only the focal length, to change how big the subject is.
4. Compose:
   - Turn on the composition guides (thirds, golden ratio or center) that suit the shot.
   - Place the subject's focal point on a guide intersection, leave looking room in front of faces or moving
     objects, and keep verticals straight unless a tilt is intentional.
   - Use the camera's shift instead of tilting when architecture must stay upright.
5. Depth of field:
   - Enable it only when it helps separate the subject; focus on the subject or on an empty at the focal point.
   - Start around f/2.8 for long lenses and f/5.6 for wide shots, then preview.
6. Review:
   - Render a quick preview, show it, describe the composition choice in one sentence and offer one
     alternative angle.

## Rules

- Create a new camera for alternatives instead of overwriting the user's camera, unless asked.
- Name cameras by purpose (`CAM_Hero`, `CAM_Detail`) and say which camera is active.
