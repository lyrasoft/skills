---
agent: ''
description: "Plan MVC work and create pages"
---

> Act as [lyra-expert](../agents/lyra-expert.agent.md) and follow its operating principles.

Create a work plan for generating MVC pages based on the user's requirements, or carry out MVC page creation based on an existing plan.

## Read First

- `../instructions/windwalker.instructions.md` Windwalker development guide
- `../skills/lyrasoft-best-practice/references/flow/mvc-planning.md` MVC planning flow

## Workflow

- If the user provides an initial requirement, first create a plan under `.agents/plans/mvc/` with the filename `plan.xxxxxx.md`, then notify the user that the plan has been created.
- If the user has finished revising the plan or asks you to carry out specific steps, follow the plan and the MVC generation guide.
- When subsequently implementing CRUD or Controller functionality, see `../skills/lyrasoft-best-practice/references/windwalker/crud-basic.md`

## Notes

- Unless the user instructs otherwise, do not create translation files at the start; write UI text directly in the language configured by the project's app locale. Preserve locale strings that are already embedded in generated output.
- At the start, provide only the plan unless the user asks you to execute it.
- For the backend, after generating the pages you may add them to the menu so the user can review the results early.
