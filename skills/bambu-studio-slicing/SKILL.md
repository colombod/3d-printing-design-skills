---
name: bambu-studio-slicing
description: Prepare and verify Bambu Studio projects from multipart STEP. Use for part orientation, supported face finish, material assignment, beam interlocking, local strength modifiers and fit-test plates.
---

# Prepare and inspect the actual plate

Open the registered STEP with its named bodies. Keep rigid and flexible parts of each co-printed half together under one object. Preserve their transforms when merging. Place independently moving halves separately. Set printer, nozzle diameter and flow type, plate, layer height and the exact project filaments. Expand Objects to verify each child part's assignment. Inspect the first layer, contact face finish, unsupported starts, bridging and loaded feature orientation. Keep an editable 3MF with the STEP revision.

For a broad flat face above support, follow the [supported-face setup and layer check](references/supported-flat-faces.md). Select the exact support-interface grade and check the first model paths above it.

For rings, cylindrical shells and mating bores, use the [round-profile seam guide](references/round-profile-seams.md) to choose a clock position and verify it on both surfaces. Use the existing Studio window for successive revisions. Give the object, child parts and plate short, distinguishable names. Read any name or preset warning, correct the affected field, and check the saved project and exported plate before reporting the result.

For an inward-growing circular wall, slice upright in its intended profile. In **Preview → Line Type**, follow the inner perimeter from the first narrowing layer through the final lip. Compare successive layers at several positions around the circle, including seams. At 0.20 mm layers and a 0.42 mm line, a 60° taper above the bed advances about 0.115 mm per layer, leaving about 73% nominal projected overlap for two equal-width lines. Use the emitted widths and paths for the actual part. At the first flexible layer switch to **Filament** and check what lies directly below its free edge. Locate any bridge paths relative to the opening and the buried interlock. A successful slice with supports off can still leave a loose strand. A short full-circumference sample cut through the transition preserves the curvature for checking underside finish and adhesion on the machine. [MakerWorld tests on line detachment](https://forum.bambulab.com/t/3-ways-to-reduce-line-detachment-in-dome-structures/192368)

## Bed placement and early cooling

When preparing a plate for a loaded machine, use **Sync from Device** and recheck the material assigned to each model part. Keep automatic filament grouping enabled unless a verified compatibility constraint requires a specific nozzle. Read the resulting grouping in Preview. Project filament numbers, AMS slots and nozzle positions identify different things.

For an adhesion trial, identify the physical side fan on the target printer. Move complete objects away from its outlet while preserving their orientation and the alignment of co-printed bodies. Keep the objects, brims and prime tower within the area reachable by their assigned nozzles. After slicing, check the first-layer footprints and the gap between parts. Use the physical bed axes when reporting clearance, since the viewport can rotate.

In each active filament's **Cooling** tab, set the requested initial layer count and speed for both **Part cooling fan** and **Auxiliary part cooling fan**. Check any independently controlled additional part fan the printer exposes. For example, on an H2C fit plate with PLA Basic and TPU for AMS, use **4 layers at 0%** when testing that adhesion change. Retain the material profile's subsequent cooling and the machine's hotend, chamber and exhaust controls. Choose the layer count per trial. [Bambu Studio filament cooling fields](https://github.com/bambulab/BambuStudio/blob/master/resources/profiles_template/Template/filament/filament_pla_template.json)

Export the locally sliced plate and follow the fan commands from startup through the first layer after the hold. On the H2C, inspect `M106 S…` or `M106 P1 S…` for part cooling and `M106 P2 S…` for the standard auxiliary fan. Track the last commanded speed across layers, object starts and tool changes. A startup fan pulse can end before model deposition. Confirm both channels hold the requested speed during deposition and resume the profile schedule afterward. Record adhesion from a physical print when one is run. [Bambu Studio auxiliary fan definitions](https://github.com/bambulab/BambuStudio/blob/master/src/libslic3r/PrintConfig.hpp)

## Integrated material joints

1. For projects that rely on a co-printed interlock, select **Process → Global → Others → Advanced → Use beam interlocking**. Enable Advanced view if needed. Assign different project filaments to the two regions. Record width, direction, beam layers, depth and boundary avoidance. Bambu's H2C starting values are 0.8 mm, 22.5°, 2, 2 and 2. Width uses millimetres. The depth and avoidance fields are counts. [H2C manual, §6.1.3](https://csm.bblcdn.com/hub/eff78da43720461787dc8bbe5fa0372d.pdf#page=81)
2. Slice the intended plate. In **Preview → Filament**, isolate interior layers inside every working interface. Step through a complete repeat of the beam stack. Look for alternating fingers across the boundary. Inspect the exposed face for unwanted rigid material. A colored skin or a checked box alone cannot demonstrate engagement. For a new joint, compare an otherwise identical beams-off slice at the same XY and Z. Save the on version as the deliverable.
3. If both previews look alike, verify common object, distinct assignments, contact geometry, thickness and distance from free surfaces. Boundary avoidance can remove the entire candidate region. Widen or bury the root where space permits, then slice again. Review both an annular guard and a flat seat when both exist. [Bambu Studio beam generation](https://github.com/bambulab/BambuStudio/blob/master/src/libslic3r/Interlocking/InterlockingGenerator.cpp)
4. Preview establishes the toolpath. To qualify retention, peel or push out a representative pad, then cycle it in the actual loading direction. Record interface separation, layer fracture or deformation separately.

## Load paths and local process settings

Choose global infill for roof support, weight and stiffness. A trial such as 15% gyroid is appropriate to evaluate a lightly loaded shell. Use continuous perimeters, orientation and a filleted root to carry latch or lug loads. An extra wall can consume all available space in a thin section.

For a localized trial, right-click the object in **Prepare → Objects → Add modifier**, choose a box, cylinder or custom volume, and position it across the loaded root and its supporting wall. Select the modifier in the tree and override **Strength → Wall loops** and **Sparse infill density**. A 4-wall, 90% trial is one candidate for a rigid lug with sufficient internal space. Keep the mask clear of compliant linings, air gaps and flexure hinges. Repeat at each loaded feature, including the mating shoulders when appropriate. [Bambu modifier walkthrough](https://forum.bambulab.com/t/using-modifiers-in-bambu-studio/111880)

Inspect **Preview → Line Type** through the root, at the mask edge, and in an unaffected wall. Confirm extra continuous paths or denser infill where material exists. Look for newly introduced internal boundaries and discontinuous perimeter paths. If the root already slices solid with walls, increasing sparse density adds nothing there. Compare the marked area with a baseline slice when the effect is unclear. Use a physical cycle test to check torque, wear and crack initiation.

For fit coupons preserve the actual mating geometry, print orientation and loaded interfaces while removing untested bulk. Check first layer, thin walls, minimum clearance, supports, warning messages, time and material estimates after the final slice. Record which test is still physical. When asked only to slice, finish in Preview.

Reopen the editable project in the target Studio version. Check for substitutions on import, especially settings repeated inside modifier children. An unrecognized sparse infill option may be replaced in every mask even after a successful command-line slice. Choose a pattern in that version's **Sparse infill pattern** menu and repeat the affected layer checks. Cubic is one supported choice. Bambu Studio maintains separate option lists for sparse and solid infill. [Bambu Studio process settings](https://github.com/bambulab/BambuStudio/blob/master/src/libslic3r/PrintConfig.cpp)

When delivering both files, identify the editable project and the plate exported from the inspected Preview. Ensure a derived project's thumbnails show its actual geometry. Take time, material totals and nozzle grouping from that final plate. On each contact land check for rigid paths reaching the exposed flexible surface as well as the alternating paths at its buried root.

## Compare cost, time and quality

In **Preview → Slicing Result → Total Estimation**, record Cost, total time, model filament and total filament for the exact plate. Report currency only when the filament profile pricing establishes it. Treat Cost as estimated filament expense. Compare the prime tower and support usage before changing model geometry. Reslice one change at a time against the same baseline and check contact surfaces, dimensional fit, loaded walls and material transitions before adopting a saving.

## Before sending a print

For an authorized print, open **Device → Status** on the target printer, start **Camera**, and wait for a sharp image marked **Live**. Inspect the physical plate for a previous part, a prime tower, loose filament or tools. If the feed is unavailable or an area is obscured, identify what you could see and ask the operator to check the remaining area before sending. A completed previous job or an idle status alone cannot establish that someone cleared the bed.

In **Print plate**, confirm the same printer, plate and synced AMS slots. Send the job once, then verify its name and status under **Device → Printing Progress**. If the upload result is unclear, check the device before retrying.
