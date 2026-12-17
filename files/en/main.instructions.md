# Main agent guidance entry

## Purpose

This file provides in-repository agent guidance, including operating rules and constraints for contributors and AI agents.

## Project overview

<!-- agents: Fill this in here -->

## Project environment and standards

- Runtime environment
  - PHP: 8.4 up (based on the `platform` setting in `composer.json`)
  - Node: 24 up
  - Windwalker: 4.2
<!-- agents: If there is no explicit instruction here, only user can update "Validation standards" section manually -->
- Validation standards
  - Browsers: Modern Chrome / Edge / Safari / Firefox
  - Security: OWASP ASVS Level 2 (e-commerce, member authentication, and similar features)
  - Color: APCA Lc 75 (minimum 60)

## Project structure

See `./instructions/architecture.instructions.md`

## Working guidance

- Task entry point: `./instructions/skills-lookup.instructions.md` - Find suitable skills and guidance documents according to the task type.
- Review entry point: `./instructions/review.instructions.md`
- Always respond to the user in Traditional Chinese.

## Guidance document directory

- `README.md`: Project overview and shared standards
  - In general, use the `## Specifications` section only for external links; put all other detailed project features and specifications in `./docs/`.
- `./instructions`: Repository-level rules and content-routing guidance
  - Keep these as concise bullet points that direct tasks to the appropriate documents.
  - They may be split by task type and file applicability, using `applyTo:` front matter to specify where they apply.
  - They may point to remote documents or MCP tools; search for and read task-relevant material before starting whenever possible.
  - `./instructions/README.md`: Instructions overview and entry point
- `./skills`: Shared skills and templates, usually loaded from remote sources. Do not modify them unless the user explicitly asks.
  - Composable skills that include multi-step workflows, examples, and resources
  - Can be installed or copied from remote sources as needed to enable a capability
  - May include different skills for different task types
  - `./skills/index.md`: Skills overview and entry point
  - `./skills/<name>/references/`: References related to a skill
- `./docs`: Long-form documents and templates
  - Load only when needed; may contain framework and library documentation, project knowledge, or operating procedure (SOP) material.
  - `./docs/index.md`: Documentation overview and entry point
- `prompts`: AI workflow prompts

### Docs sections and long-document loading rules

`./docs` may contain longer reference documents. Follow a just-in-time loading approach; do not read the entire directory up front:

- `./docs/index.md`: Start here for the document overview and section index to quickly determine what is relevant.
- `./docs/templates/`: Document templates, structure, and writing guidance; consult this when creating or revising documents.
- When adding a docs category, update this section so future users know when to load it.
- If unsure which document to read, start with `./docs/index.md`, then locate only the relevant long-form document for the topic.

Keep these sections concise and extensible so new documentation categories can be added without rewriting the whole file.

## Review entry point

See `./instructions/review.instructions.md` for the review entry point.

## Skills lookup

@./instructions/skills-lookup.instructions.md
