---
name: onshape-parametric-design
description: Create and revise human-editable mechanical models in Onshape from measurements, reference photos and product requirements. Use for dimension-driven sketches, mating parts, configurable variants and STEP handoffs.
---

# Parametric mechanical design in Onshape

Start with the actual assembly. Establish the seating plane, center or locating faces, orientation datum, and keep-out volumes for controls, glass and moving parts. For photographs with rulers at different depths, follow [reference photo measurement](references/reference-photos.md). Record the source and uncertainty of any measurement that controls contact.

Give the reviewer a short, named list of driving inputs in a Variable Studio, Part Studio variable table or configuration panel. Describe each with units and meaning, especially radial versus diametral clearance. Use expressions to derive offsets, seat and roof heights, mating diameters and pattern positions. Place variables before features that consume them. An input is ready when changing it in the browser alters the intended geometry. [Onshape variable table](https://cad.onshape.com/help/Content/PartStudio/variable_table.htm)

Represent different product choices with configuration inputs. For a carrier, separate storage mode from fit clearance. Device-only mode should shrink the outside envelope while preserving retention and the mating lock. One shared model can serve several sizes. Put invalid combinations outside the supported range or surface a descriptive regeneration error. [Onshape configurations](https://cad.onshape.com/help/Content/PartStudio/configurations.htm)

Build a feature tree someone can read in order. For example, use a master radial section, shell and seat, finger reliefs, lug and mating track, then cosmetic details. Name the features by function. Use origins, planes, construction axes, symmetric constraints and driving dimensions for design intent. Pattern the repeated geometry from the constrained seed. Check intended fixed profiles for remaining degrees of freedom in Sketch diagnostics. Use driven dimensions for inspection. A custom feature can implement a repeated operation while the Part Studio owns accessible inputs and the reviewer can inspect the functional stages. [Construction geometry](https://www.onshape.com/en/resource-center/tech-tips/using-construction-lines) · [Constraint manager](https://www.onshape.com/en/resource-center/tech-tips/sketch-constraint-manager)

For bayonets, derive track length, entry, stops and exterior pattern phase from the same angle datum. Distinguish an end stop from a detent that resists back-rotation. Check insertion, swept travel, clearance at the stop and incorrect clocking. For protective linings, distinguish the rigid load path, allowable contact surfaces and zones that must stay clear under lateral movement. Keep both grip cutouts reachable. For cable storage, draw the largest plug tangentially, including far corners and strain relief, and check winding length, cross-section and bend radius.

In the actual browser model change a driving dimension, regenerate, measure a resulting dimension on both mating parts, and restore the desired default. Exercise each requested configuration, including dependency suppression. Share the Part Studio link and the exact control names. Export registered multipart STEP for downstream slicing, inspect the reimported body count and bounds, and isolate fit coupons from cosmetic surfaces. Document what remains to be tested on the physical parts.
