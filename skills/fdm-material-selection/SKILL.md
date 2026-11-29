---
name: fdm-material-selection
description: Choose filament by part function, service conditions, print orientation and printer or feeder compatibility. Use for rigid structures, fatigue-sensitive mechanisms, protective linings and mixed-material decisions.
---

# Select materials by service condition

Break the assembly into functional regions. For each, pair the actual load or exposure with a property and a test: shell bending under bag pressure, repeated latch deflection, retention of a liner in peel, surface marking after repeated insertion, or dimensional stability under heat. Record the intended environment and the consequences of a failed fit.

Use the manufacturer's exact grade and current TDS. Compare the applicable test method, XY and Z orientation, conditioning and heat-deflection load. A material family name alone cannot establish feed-path compatibility, a scratch limit, or the strength of a joint. Record the assumptions passed to the slicer and the test that could change the selection. [Bambu filament comparison](https://cdn1.bambulab.com/filament/filament-guide/250123/filament-guide-en.pdf)

| Design need | Candidate and decision |
| --- | --- |
| Stiff, dimensionally reviewable indoor prototype | PLA Basic. Confirm service temperature against the grade's heat-deflection data before using an enclosed-car or sun-exposed requirement. |
| Rigid housing subject to handling impacts | Compare the available PETG grade and the selected PLA grade for the actual loading direction. Include layer adhesion, stiffness and dimensional repeatability. Recheck clearance after a grade change. |
| Outdoor exposure | Evaluate an ASA grade for UV and service temperature, and check the printer, enclosure, ventilation and warping guidance for that grade. |
| Protective lining through an AMS | Bambu TPU for AMS is Shore 68D. Provide yielding geometry where compliance is needed, with a broad contact land and smooth contact paths. Try the actual finish against a representative surface. Soft TPU grades require a separate feed-path check. |

For TPU for AMS, Bambu reports 22.4 MPa XY tensile strength and 11.2 MPa Z. These are printed tensile specimens. A peel coupon in the proposed print orientation assesses a PLA–TPU interface. A section matching the intended pad thickness, backing and perimeter count assesses how much it compresses. Preserve clearance at the screen when the device shifts. [TPU for AMS TDS](https://store.bblcdn.eu/s8/default/0b83dc5419534babb4287686cb8c7375/Bambu_TPU_for_AMS_Technical_Data_Sheet.pdf) · [Product and handling guidance](https://uk.store.bambulab.com/products/tpu-for-ams)

For a PLA face that needs breakaway support, specify a separate temporary interface material. Bambu Support for PLA, Bambu Support for PLA/PETG and Bambu PETG Basic have distinct Studio profiles. Match the spool label and machine preset. PETG Basic can serve as the interface over a PLA support base. Check release and surface flatness on the intended orientation before relying on the finish. [Bambu material-pair recommendations](https://github.com/bambulab/BambuStudio/blob/master/resources/profiles/BBL/filament/support_recommended_params.json) · [PETG Basic print trial with photos](https://forum.bambulab.com/t/cannot-print-petg-as-a-support-interface-with-pla/73640/5)

Hand off each material's role and exact profile, printer, nozzle diameter and flow type, plate, drying conditions from the grade sheet, and permitted material combination. Keep physical AMS loading separate from the project filament assignment. For polymers with weak mutual adhesion, choose an integrated mechanically keyed joint or a separately captured insert according to the assembly requirement. For a co-printed joint, tell the slicer operator which buried interfaces must show interlocking and which contact surfaces must remain one material.
