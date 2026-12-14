# Guidance for writing instructions

## Purpose

When a user asks to add rules to `instructions`, `skills`, or `docs`, that does not mean everything should be put in `instructions`. Instead, divide the content among the most suitable locations according to the nature and frequency of use of the rules.

## Classification rules

When a user asks to "add rules to instructions / skills / docs", use these criteria:

- `instructions`: Repository-level rules and content-routing guidance
- `skills`: Shared skills and templates; do not modify them unless the user explicitly asks.
- `docs`: Long-form documentation and templates
  - The project root `README.md` does not need to contain feature documentation; put it under `../docs/`.

For details, see `../main.instructions.md#guidance-document-directory`

## Editing principles

- File links:
  - Use the `path` (back quote enclosed) format for important file links or guidance.
  - When a heading is needed, use a Markdown link: `[display text](relative path)`.
  - Use the `@link` format when directly importing and expanding document content.
  - Start all file and relative paths with `./`. Paths without `./` are resolved from the project root.
  - Use the `<URL>` format for remote URLs.
- Use concise bullet points; avoid too much background unless the behavior has a specific context or constraint.
- Avoid sensitive information, product confidential information, deployment settings, and keys.

### Skills writing principles

See the public guidelines:

- <https://www.skillsdirectory.com/docs/writing-effective-skills> Writing Effective Skills
- <https://www.skillsdirectory.com/docs/skill-md-format> Skill MD Format
- <https://www.skillsdirectory.com/docs/skill-file-structure> Skill File Structure

## Validation

- The content remains Markdown-only.
- Keep guidance concise, organized as bullet points, and extensible; avoid lengthy explanations.
- Put detailed project features and specifications in `./docs/`.
- Skills are installed externally. Do not modify them unless the user asks you to update them or write shared skills.
