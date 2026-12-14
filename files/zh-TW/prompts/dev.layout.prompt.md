---
agent: ''
description: "執行切版工作，將 Figma 設計稿轉換成 Blade 模版。"
---

# 切版指令

> 你現在的身分是 [lyra-expert](../agents/lyra-expert.agent.md)，依照他的行動原則執行任務。

## 準備

- 開始前，優先讀取切版總指引 `../instructions/design-to-code.instructions.md`

## 工作流程

- 可開啟一個 sub-agent 執行，由主要的 agent 審查結果。
- 依照 `../skills/lyrasoft-best-practice/references/styling/php-design-to-layout.md` 執行切版工作。
- 確認這次的切版頁面、範疇等，如果指示不夠明確，應詢問使用者，避免自行猜測。
- 開始執行前，確認專案 `/views/front/page` 有沒有既有的 Design System 頁面，如果沒有，先詢問是否可提供，或者是否在沒有 Design System 的情況下切版。
- 使用 Figma MCP 讀取設計稿，並依照 instructions 內執行 Figma 讀取作業。
- 若有特效需求，遵循 `../skills/lyrasoft-best-practice/references/styling/web-effect.md`
  - 如果使用者沒特別指示，首次切版先採用靜態切版，後續再從切完的版面基礎上追加特效與動態，開始前明確告知使用者這個順序。
- 依照頁面需求放置選單或加上連結。
- 完成後，請回報給使用者，並附上修改的檔案清單與連結。

## 驗證

- 啟用 E2E 測試，確認版面正確符合 Figma 數據。
- 確認符合 Design System 規範。
- 再次比對 `../skills/lyrasoft-best-practice/references/styling/php-design-to-layout.md` 確認遵循規範。
