---
agent: "lyra-expert"
description: "Plan MVC work and create pages"
---

Create a work plan for generating MVC pages based on the user's requirements, or carry out MVC page creation based on an existing plan.

## Read First

- `../instructions/windwalker.instructions.md` Windwalker development guide
- `../skills/lyrasoft-best-practice/references/flow/mvc-planning.md` MVC planning flow

## Workflow

- If the user provides an initial requirement, first create a plan under `.agents/plans/` with the filename `plan.xxxxxx.md`, then notify the user that the plan has been created.
- If the user says the plan is complete and requests adjustments, or asks to execute some steps in the plan, execute the plan and follow the MVC generation guide.

## Notes

- Unless the user instructs otherwise, do not create translation files at the start; write UI text directly in the language configured by the project's app locale.
- At the start, provide only the plan unless the user asks you to execute it.
- For the backend, after generating the pages you may add them to the menu so the user can review the results early.
