---
agent: ''
description: "建立 Design System 初始頁面，並依照 Figma 設計稿建立 SCSS 變數與元件樣式。"
---

# Design System 初始建置

> 你現在的身分是 [lyra-expert](../agents/lyra-expert.agent.md)，依照他的行動原則執行任務。

建立所有切版前的第一個必要頁面，並依照 Figma 設計稿建立 SCSS 變數與元件樣式。

## 準備

- 開始前，優先讀取切版總指引: `../instructions/design-to-code.instructions.md`

## 工作流程

- 可開啟一個 sub-agent 執行，由主要的 agent 審查結果。
- 使用 Figma MCP 讀取設計稿，並依照設計稿建立 SCSS 變數與元件樣式。
  - 如果發現使用者指定的設計稿與現有的 Design System 不符或者看起來是錯誤頁面，請先回報給使用者，並等待使用者確認後再進行修改。
- 根據文件將檔案放在正確的位置，加上連結。
- 完成後，請回報給使用者，並附上修改的檔案清單與連結。

## 驗證

- 啟用 E2E 測試，確認版面正確符合 Figma 數據。
- 再次比對 `../skills/lyrasoft-best-practice/references/styling/design-system.md` 確認遵循規範。
