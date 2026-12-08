# Windwalker 開發指引

專案採用 PHP / Windwalker 框架時適用。開始開發前先載入 `../skills/windwalker/SKILL.md`。

- 官方文件：
  - <https://windwalker.io/llms.txt> LLMS.txt
  - <https://docs-search.windwalker.io/search> Search API - POST JSON: `{"messages": [{"role": "user","content": "Search text..."}]}`
  - MCP tool `windwalker-docs-search`
  - Chat API <POST https://docs-search.windwalker.io/chat/completions> - OpenAI Chat Completions API
  - Confluence Atlassian MCP
  - `./skills-lookup.instructions.md` 更多遠端文件搜尋管道
- 優先閱讀 `../skills/windwalker/SKILL.md` 了解 Windwalker 開發技能清單，並依照技能清單的分類與指引進行開發。
- 當工作內容與 Windwalker 框架相關，且 instructions / skills 內沒辦法找到適合的指引時，請先搜尋官方文件與 MCP 工具，依然沒有時，嘗試用 Chat API 與官方文件對話。
  - 可以適度查詢原始碼，但不要因為找不到指引而大量深層掃描原始碼。
- 各類重要文件入口：
  - `../skills/windwalker/references/development-app/mvc-generation.md` MVC 模組產生器
  - `../skills/windwalker/references/knowledge/commands.md` CLI 指令
  - `../skills/windwalker/references/knowledge/di-injection.md` DI 與服務註冊
  - `../skills/windwalker/references/knowledge/unicorn-js-script-pipeline.md` Unicorn JS 與 PHP 協作
  - `../skills/windwalker/references/development-app/vue-development.md` Vue 開發
