# 夏木樂 Code Review 指引

## 重要指示

這是夏木樂專案的 Code Review 指引，主要針對 Windwalker 4 專案的開發流程與程式碼審查提供指導。請遵循以下原則進行程式碼審查：

- 優先用繁體中文回應
- 優先閱讀規範文件，再開始 review
- 如果一次審查範圍包含多種不同語言或範疇的程式碼，可以用多個 sub-agent 專注審查，再由主 agent 統整 review 結果。
- 安全性優先，請注意程式碼中可能存在的安全漏洞
- 保持程式碼簡潔易讀，遵循專案的程式碼風格指南
- 說明 review 建議時，不要太繞口，用簡潔白話講解

## 審查指引

- [Assets 檔案管理審查指引](instructions/assets-review.instructions.md)
- [PHP 審查指引](instructions/php-review.instructions.md)
- [CSS / SCSS / HTML 審查指引](instructions/css-html-review.instructions.md)
- [SQL 審查指引](instructions/sql-review.instructions.md)
- [TypeScript 審查指引](instructions/ts-review.instructions.md)
- [Vue 審查指引](instructions/vue-review.instructions.md)

## 規範文件

- [總指引（審查範圍包含各類程式語言時）](../files/zh-TW/skills/lyrasoft-best-practice/references/cs/code-quality-index.md)
- HTML / CSS / SCSS 切版相關規範
  - [CSS / SCSS Code Style](../files/zh-TW/skills/lyrasoft-best-practice/references/cs/css-cs.md)
  - [CSS / SCSS 品質規範](../files/zh-TW/skills/lyrasoft-best-practice/references/cs/css-code-quality.md)
  - [修改 Bootstrap 變數、自定義顏色](../files/zh-TW/skills/lyrasoft-best-practice/references/styling/bootstrap-scss.md)
  - [BEM 命名規範](../files/zh-TW/skills/lyrasoft-best-practice/references/cs/bem.md)
  - [切版相關 Best Practice](../files/zh-TW/skills/lyrasoft-best-practice/references/styling/)
- PHP 與後端
  - [PHP 品質規範](../files/zh-TW/skills/lyrasoft-best-practice/references/cs/php-code-quality.md)
  - [Windwalker 4 開發指引](../files/zh-TW/instructions/windwalker.instructions.md)
  - [Windwalker CRUD 開發規範](../files/zh-TW/skills/lyrasoft-best-practice/references/windwalker/crud-basic.md)
- 前端
  - [TypeScript 品質規範](../files/zh-TW/skills/lyrasoft-best-practice/references/cs/ts-code-quality.md)

## 最佳實踐

- [ORM & DB 操作最佳實踐](../files/zh-TW/skills/lyrasoft-best-practice/references/windwalker/orm-best-practices.md)
- [TypeScript in MVC](../files/zh-TW/skills/lyrasoft-best-practice/references/windwalker/mvc-ts-best-practices.md)

## 參考文件

- [Windwalker 4 官方文件 llms.txt](https://windwalker.io/llms.txt) - Windwalker 4 專案的官方文件索引，提供各種開發相關的文件連結。
  - [官方文件搜尋 API](https://docs-search.windwalker.io/search) - 使用 POST JSON 搜尋 Windwalker 4 官方文件。
  - [官方文件 MCP](https://docs-search.windwalker.io/mcp) - Windwalker 4 專案的官方文件 MCP (type=http) 伺服器，提供文件搜尋與查詢功能。
