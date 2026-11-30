# Infill, modifiers and surface defects

## Choose infill for the job it does

| Feature and purpose | First comparison | Evidence to inspect |
| --- | --- | --- |
| Broad lid with a flat top | Compare rectilinear with the existing pattern at equal density. Compare the free span between supporting lines directly under the first solid layer. | Preview the first roof layer and its support at the preceding layer. If the roof sags, try closer spacing immediately beneath it or additional top thickness. Compare time and grams. |
| Lightweight shell loaded from several directions | Compare gyroid and cubic at the same wall count, material and density. Gyroid avoids crossing its own extrusion lines within a layer. | Check whether the shell contains enough interior space to form the pattern. Test stiffness in the actual loading direction. |
| Twist-lock lug or track | Inspect the smallest section at the root. Where sparse infill exists, compare inherited density with a small high-density region. Where walls already fill the root, examine root thickness, fillet and print orientation. | Follow continuous extrusions from lug into shell. Cycle the lock and inspect the root for cracking. A 90% setting describes sparse fill, not a strength rating. |
| Flexible contact ring | Inspect walls and solid skins first. In a thin ring they can occupy the entire section. Vary infill only where sparse paths exist. | Test compression, lift-out and contact on the intended rim using the actual filament. |

Pattern, density, wall count and orientation answer different questions. Hold the others fixed for a comparison. Grid crosses previously deposited lines on the same layer, which is worth checking if the nozzle catches on infill. A round outer shape alone gives little reason to choose concentric infill. [Prusa infill patterns](https://help.prusa3d.com/article/infill-patterns_177130) · [Prusa layers and perimeters](https://help.prusa3d.com/article/layers-and-perimeters_1748)

## Give the override the right scope

- **Object settings** suit a shell that needs the same walls throughout.
- **Height range** suits a circumferential band. Cover the full rigid-shell cross-section at the required Z interval. On a multipart object check the resulting TPU paths as well. If the range changes a compliant part, restrict the modifier volume to the rigid shell. Check for a horizontal transition where the band begins and ends.
- **Local modifier** suits a lug root that needs denser sparse fill. In Prepare → Objects, select the modifier and override only sparse density and, if needed, sparse pattern. Reset its local wall count to inherited. Typing the current parent value leaves a local setting that can diverge after a preset change. Check each repeated instance for stale overrides.
- **CAD change** suits missing material, a protruding fragile tab, insufficient track engagement or an unsupported ledge. A parameter modifier affects existing material where it overlaps the model. A negative volume removes material. Neither a reinforcement label nor an infill percentage creates a load path across a gap.

Studio’s slicing implementation intersects modifier slices with the parent and assigns the intersected material to a region. Different perimeter settings can therefore introduce new wall paths along the region boundary. [Bambu Studio slicing implementation](https://github.com/bambulab/BambuStudio/blob/master/src/libslic3r/PrintObjectSlice.cpp) · [Prusa modifier scope](https://help.prusa3d.com/article/modifiers_1767)

## Diagnose the mark before editing the preset

1. Find the height and clock position on the part. Inspect the corresponding STEP section and the unmodified slice. Use the same placement, material profiles and layer height for the comparison.
2. **Repeated marks at modifier ends:** reset just the local wall override, retain the infill settings and reslice. In Preview → Line Type isolate one affected layer. Follow the exterior extrusion through both ends of each modifier with the toolpath slider. Compare a layer below the modifier. A smooth rendered cylinder can still contain several exterior starts.
3. **One vertical stripe:** turn on Seams. Compare Rear and Random with the same scarf settings. Check several consecutive layers. Random distributes start positions and can leave scattered surface marks. The seam overlay identifies locations; a physical sample establishes the finish.
4. **Horizontal line at a shelf or floor:** inspect changes in solid fill, outer-wall speed and layer time across that height. Test one change on a short section retaining the floor-to-wall transition. Cooling and shrinkage can leave a line even with continuous exterior paths. [Prusa investigation of the Benchy hull line](https://help.prusa3d.com/article/the-benchy-hull-line_124745)
5. **A flexible part slices rigid:** expand both objects and read each child’s filament number against Project Filaments. Switch Preview to Filament and inspect the seat and guard layers. If both spools are white, use the legend and isolate the paths. Check material usage and both actual AMS slots in the send dialog. A correct part name or a loaded spool is insufficient evidence of assignment.

In a controlled under-puck carrier comparison, three local track modifiers with a four-wall override produced seven or nine exterior extrusion runs longer than 1 mm per layer over 33 upper base layers. Resetting the wall override while retaining 90% cubic sparse fill gave one measured run on each of those layers. Random seam placement addressed a separate stacked-start stripe. These observations establish a toolpath improvement. Printed finish and lock durability require physical inspection.
