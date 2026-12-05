---
agent: "lyra-expert"
description: "Create the initial Design System page and define SCSS variables and component styles from the Figma design."
---

# Design System Initial Setup

Create the first required page before implementing any layouts, and define SCSS variables and component styles according to the Figma design.

## Workflow

- You may delegate the work to a sub-agent, then review its results.
- Before starting, prioritize reading the following documents. The Design System is an important foundation for subsequent work, so follow its standards carefully:
  - `../instructions/assets.instructions.md` Asset and compilation guide
  - `../instructions/cs.instructions.md` Coding standards guide
  - `../instructions/windwalker.instructions.md` Windwalker development guide
  - `../skills/lyrasoft-best-practice/references/organizing/css-scss-organizing.md` CSS / SCSS organization guide
- Follow `../skills/lyrasoft-best-practice/references/styling/design-system.md` to create the Design System page and SCSS variables.
- Use the Figma MCP to inspect the design and create SCSS variables and component styles accordingly.
  - If the specified design does not match the existing Design System or appears to be the wrong page, report this to the user and wait for confirmation before making changes.
- Put files in the correct locations according to the documentation and link them as needed.
- When finished, report the changed files to the user and include links.

## Validation

- Enable E2E tests to confirm the layout matches the Figma specifications.
- Recheck `../skills/lyrasoft-best-practice/references/styling/design-system.md` to confirm compliance.
