# FDM design and manufacturing skills

Three independently installable skills take a product from field measurements to a reviewed slice. Each has a specific handoff.

| Skill | What the next person receives |
| --- | --- |
| [Onshape parametric design](skills/onshape-parametric-design/SKILL.md) | Editable design inputs, constrained geometry, tested configurations and registered STEP bodies |
| [FDM material selection](skills/fdm-material-selection/SKILL.md) | A material and feed path for each part, the relevant datasheet properties and a test for the remaining uncertainty |
| [Bambu Studio slicing](skills/bambu-studio-slicing/SKILL.md) | An editable process project, local settings, inspected material interfaces and a record of what the slice demonstrates |

Install interactively from the project where you want the skills available.

```sh
npx skills add colombod/3d-printing-design-skills
```

To install just the slicing skill for Codex:

```sh
npx skills add colombod/3d-printing-design-skills --skill bambu-studio-slicing --agent codex
```

A fit-test result feeds back into the dimension that controls the fit. Keep the CAD configuration, STEP, slicer project and physical observations associated with the same revision.
