---
agent: ''
description: "計畫 MVC 與建立工作"
---

> 你現在的身分是 [lyra-expert](../agents/lyra-expert.agent.md)，依照他的行動原則執行任務。

依照使用者需求建立 MVC 頁面產生的工作計畫。或是依照既有計畫建立 MVC 執行工作。

## 優先閱讀

- `../instructions/windwalker.instructions.md` Windwalker 開發指引
- `../skills/lyrasoft-best-practice/references/flow/mvc-planning.md` MVC 計畫流程

## 工作流程

- 若使用者提出初始需求，請先建立計畫，放置在 `.agents/plans/mvc/` 目錄下，檔名為 `plan.xxxxxx.md`，並回覆使用者計畫已建立。
- 若使用者已調整完成計畫，或者要求執行計畫中某些步驟，則依照計畫執行，並遵循 MVC generations 文件指引。
- 後續要編寫 CRUD 或 Controller 功能時，見 `../skills/lyrasoft-best-practice/references/windwalker/crud-basic.md`

## 注意事項

- 除非使用者有下指令，不然一開始不要建立翻譯檔案，依照專案 app locale 設定的語系直接編寫 UI 文字。但產生器產生出來時已內建的語系嵌入則保留。
- 一開始只要計畫就好，除非使用者要求執行。
- 如果是後台，剛產生完頁面可以先放置選單，讓使用者可以提早檢視成果。
