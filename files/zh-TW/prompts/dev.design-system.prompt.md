---
agent: "lyra-expert"
description: "建立 Design System 初始頁面，並依照 Figma 設計稿建立 SCSS 變數與元件樣式。"
---

# Design System 初始建置

建立所有切版前的第一個必要頁面，並依照 Figma 設計稿建立 SCSS 變數與元件樣式。

## 工作流程

- 可開啟一個 sub-agent 執行，由主要的 agent 審查結果。
- 開始前，優先讀取以下文件。Design System 是後續工作的重要基礎，務必嚴格遵循規範：
  - `../instructions/assets.instructions.md` Asset 與編譯指引
  - `../instructions/cs.instructions.md` 程式碼規範指引
  - `../instructions/windwalker.instructions.md` Windwalker 開發指引
  - `../skills/lyrasoft-best-practice/references/organizing/css-scss-organizing.md` CSS / SCSS 組織規範指引
- 遵循 `../skills/lyrasoft-best-practice/references/styling/design-system.md` 的指引，建立 Design System 頁面與 SCSS 變數。
- 使用 Figma MCP 讀取設計稿，並依照設計稿建立 SCSS 變數與元件樣式。
  - 如果發現使用者指定的設計稿與現有的 Design System 不符或者看起來是錯誤頁面，請先回報給使用者，並等待使用者確認後再進行修改。
- 根據文件將檔案放在正確的位置，加上連結。
- 完成後，請回報給使用者，並附上修改的檔案清單與連結。

## 驗證

- 啟用 E2E 測試，確認版面正確符合 Figma 數據。
- 再次比對 `../skills/lyrasoft-best-practice/references/styling/design-system.md` 確認遵循規範。
