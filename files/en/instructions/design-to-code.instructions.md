# Shared Design-to-Code Layout and Templating Guide

## Work types

### General layout adjustments and fixes

Read these documents first:

- `../instructions/assets.instructions.md` Asset and compilation guide
- `../instructions/cs.instructions.md` Coding standards guide
- `../instructions/windwalker.instructions.md` Windwalker development guide
- `../skills/lyrasoft-best-practice/references/organizing/css-scss-organizing.md` CSS / SCSS organization guide

### Design System

- `../skills/lyrasoft-best-practice/references/styling/design-system.md` Design System guide

### Interactions, effects, animation, entrance effects, etc.

- `../skills/lyrasoft-best-practice/references/styling/web-effect.md` Web effects guide

## Cautions

### Icons and images

- We have a Font Awesome Pro license. Prefer the v6 CSS class approach, use icon classes that match the Figma design, and apply the specified size and color.
- If the design uses a custom icon or there is not enough information to find a suitable Font Awesome icon, try converting it to SVG and placing it in an appropriate location.
- See `fontAwesomeScript` in `FrontMiddleware|AdminMiddleware` for the included CSS class set.

### Figma layout implementation

- If the `figma-design-to-code` skill is not installed in the environment, ask the user to install it in their global skills with:
  ```
  npx skills@latest add figma/mcp-server-guide --skill figma-design-to-code
  ```
  If you cannot install it yourself, provide the command for the user to run.
- Use the Figma MCP to inspect the design and create SCSS variables and component styles accordingly.
- If the target scope is an entire page and the specified page or canvas is large, inspect the design in sections. Ask the user if the scope appears unusual.
- If the specified design does not match the existing Design System or appears to be the wrong page, report this to the user and wait for confirmation before making changes.

## Validation

- Enable E2E tests to confirm the layout matches the Figma specifications.
- Confirm compliance with the Design System.
- Recheck `../skills/lyrasoft-best-practice/references/styling/php-design-to-layout.md` to confirm compliance.
