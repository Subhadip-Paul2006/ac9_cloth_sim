---
title: Use your own avatar
sidebar_position: 3.5
---

# Use your own avatar

If your scene already has a body, skip **Add Avatar**. Save the .blend file, then check the mesh before placing the first piece.

## Prepare the body

- **Choose one mesh object.** Pick the body, not its rig or a collection. Keep hair, eyes, accessories and existing clothes separate so they don't change the body's height or cross-sections. If the cloth needs to hit another mesh, register that object under [Lists → Collision](pieces.md).
- **Check the size in world space.** Open **Item → Dimensions** in the 3D Viewport sidebar. AC9 treats one Blender unit as one metre. For example, a standing avatar 170 cm tall should span about 1.70 units along Z. Changing **Units** on the Setup panel only changes how lengths are displayed.
- **Stand upright, facing −Y**, with the torso centred over X = 0. Leave space between the arms and torso and between the legs. Start with an A pose or a T pose.
- **Pose a rigged body before dressing.** AC9 reads the evaluated mesh, including active modifiers and the rig's pose, with the object's world transform. You don't have to apply transforms just for detection. Animation during simulation isn't supported.
- **Check the outline at each measurement.** Aim for a clean, closed section where a tape goes around the body. Holes and extra surfaces can break or distort the section. There is no fixed polygon count. Successful detection doesn't mean the whole mesh is watertight.

## Set the body and check the fit

1. In **Body**, choose the mesh by name or with the eyedropper. With a garment and body set, look for guides around the torso, neck, arms and legs.
2. **If guides are missing**, press **Detect**. If detection fails, check the pose, scale and centre line above. If just one guide is off, use [Placement → Edit Guides](placement.md#body-and-guides), then **Done**. Edits are saved on a writable body for new garments in the same pose and shape.
3. For dimensions, open **Body → Measure → Measure Body**. Check the height and where each line runs. If the size is wrong, correct the mesh scale and measure again. If a line is too high or low, move it with [Edit Measure](measure.md).

**Switching bodies?** If pieces are already placed, selecting a different body keeps the old guides. Press **Detect** to rebuild the pieces on the new guides. Manual offsets are kept, so check placement again.

## Why can a sleeveless top pass through an arm?

If no piece is placed on an arm guide, the simulation leaves out the arm surfaces identified by the guides. [Diagnose](diagnosis.md) also skips those surfaces for pieces not on arm guides. A count of zero vertices inside the body doesn't rule out clipping there. Rotate the view and check the armholes and shoulder overhang before continuing.
