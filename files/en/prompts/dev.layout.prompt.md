---
agent: "lyra-expert"
description: "Implement the page layout by turning the Figma design into a Blade template."
---

# Page Layout Implementation

## Workflow

- You may delegate the work to a sub-agent, then review its results.
- Before starting, prioritize reading the following documents. The Design System is an important foundation for subsequent work, so follow its standards carefully:
  - `../instructions/assets.instructions.md` Asset and compilation guide
  - `../instructions/cs.instructions.md` Coding standards guide
  - `../instructions/windwalker.instructions.md` Windwalker development guide
  - `../skills/lyrasoft-best-practice/references/organizing/css-scss-organizing.md` CSS / SCSS organization guide
- Follow `../skills/lyrasoft-best-practice/references/styling/php-design-to-layout.md` for the layout implementation.
- Clarify which page and scope the user wants implemented. If the instructions are unclear, ask the user rather than guessing.
- Before starting, check whether the project has an existing Design System page under `/views/front/page`. If not, ask whether the user can provide one or whether implementation may proceed without it.
- Use the Figma MCP to inspect the design and create SCSS variables and component styles accordingly.
  - If the specified design does not match the existing Design System or appears to be the wrong page, report this to the user and wait for confirmation before making changes.
- Put files in the correct locations according to the documentation, and add menu links using the header menu or the specified menu registration structure.
  - The top navigation menu is usually at `resources/menu/front/mainmenu.menu.php`.
  - See the menu documentation: <https://windwalker.io/documentation/luna/systems/menu/static-menus.html#loading-from-files>
- When finished, report the changed files to the user and include links.

## Validation

- Enable E2E tests to confirm the layout matches the Figma specifications.
- Confirm compliance with the Design System.
- Recheck `../skills/lyrasoft-best-practice/references/styling/php-design-to-layout.md` to confirm compliance.
