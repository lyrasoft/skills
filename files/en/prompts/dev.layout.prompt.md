---
agent: ''
description: "Implement the page layout by turning the Figma design into a Blade template."
---

# Page Layout Implementation

> Act as [lyra-expert](../agents/lyra-expert.agent.md) and follow its operating principles.

## Preparation

- Before starting, prioritize reading the overall layout implementation guide: `../instructions/design-to-code.instructions.md`

## Workflow

- You may delegate the work to a sub-agent, then review its results.
- Follow `../skills/lyrasoft-best-practice/references/styling/php-design-to-layout.md` for the layout implementation.
- Clarify which page and scope the user wants implemented. If the instructions are unclear, ask the user rather than guessing.
- Before starting, check whether the project has an existing Design System page under `/views/front/page`. If not, ask whether the user can provide one or whether implementation may proceed without it.
- Use the Figma MCP to inspect the design and follow the Figma-reading workflow in the instructions.
- If visual effects are requested, follow `../skills/lyrasoft-best-practice/references/styling/web-effect.md`.
  - Unless the user specifies otherwise, implement a static layout first, then add effects and motion on top of the completed layout. Clearly tell the user about this sequence before starting.
- Add menus or links as required by the page.
- When finished, report the changed files to the user and include links.

## Validation

- Enable E2E tests to confirm the layout matches the Figma specifications.
- Confirm compliance with the Design System.
- Recheck `../skills/lyrasoft-best-practice/references/styling/php-design-to-layout.md` to confirm compliance.
