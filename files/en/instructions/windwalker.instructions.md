# Windwalker development guidance

Applies when a project uses PHP / the Windwalker framework. Load `../skills/windwalker/SKILL.md` before starting development.

- Official documentation:
  - LLMS.txt <https://windwalker.io/llms.txt>
  - Search API <https://docs-search.windwalker.io/search> - POST JSON: `{"messages": [{"role": "user","content": "Search text..."}]}`
  - MCP tool `windwalker-docs-search`
  - Chat API <POST https://docs-search.windwalker.io/chat/completions> - OpenAI Chat Completions API
  - Confluence Atlassian MCP
  - More remote documentation search channels `./skills-lookup.instructions.md`
- First read `../skills/windwalker/SKILL.md` to understand the list of Windwalker development skills, then develop according to its categories and guidance.
- When work is related to the Windwalker framework and no suitable guidance can be found in the instructions or skills, search the official documentation and MCP tools first. If they still do not provide an answer, use the Chat API to ask questions about the official documentation.
  - You may consult the source code as needed, but do not conduct extensive deep scans just because you cannot find guidance.
- Important documentation entry points:
  - `../skills/windwalker/references/development-app/mvc-generation.md` MVC module generator
  - `../skills/windwalker/references/knowledge/commands.md` CLI commands
  - `../skills/windwalker/references/knowledge/di-injection.md` DI and service registration
  - `../skills/windwalker/references/knowledge/unicorn-js-script-pipeline.md` Unicorn JS and PHP collaboration
  - `../skills/windwalker/references/development-app/vue-development.md` Vue development
