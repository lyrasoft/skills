---
agent: "lyra-expert"
description: "執行切版工作，將 Figma 設計稿轉換成 Blade 模版。"
---

# 切版指令

## 工作流程

- 可開啟一個 sub-agent 執行，由主要的 agent 審查結果。
- 開始前，優先讀取以下文件。Design System 是後續工作的重要基礎，務必嚴格遵循規範：
  - `../instructions/assets.instructions.md` Asset 與編譯指引
  - `../instructions/cs.instructions.md` 程式碼規範指引
  - `../instructions/windwalker.instructions.md` Windwalker 開發指引
  - `../skills/lyrasoft-best-practice/references/organizing/css-scss-organizing.md` CSS / SCSS 組織規範指引
- 依照 `../skills/lyrasoft-best-practice/references/styling/php-design-to-layout.md` 執行切版工作。
- 確認這次的切版頁面、範疇等，如果指示不夠明確，應詢問使用者，避免自行猜測。
- 開始執行前，確認專案 `/views/front/page` 有沒有既有的 Design System 頁面，如果沒有，先詢問是否可提供，或者是否在沒有 Design System 的情況下切版。
- 使用 Figma MCP 讀取設計稿，並依照設計稿建立 SCSS 變數與元件樣式。
  - 如果發現使用者指定的設計稿與現有的 Design System 不符或者看起來是錯誤頁面，請先回報給使用者，並等待使用者確認後再進行修改。
- 根據文件將檔案放在正確的位置，依照 header or 指定的選單註冊檔案結構加上選單連結。
  - 頂部導航選單通常位在: `resources/menu/front/mainmenu.menu.php`
  - 選單編寫文件請見: <https://windwalker.io/documentation/luna/systems/menu/static-menus.html#loading-from-files> 
- 完成後，請回報給使用者，並附上修改的檔案清單與連結。

## 驗證

- 啟用 E2E 測試，確認版面正確符合 Figma 數據。
- 確認符合 Design System 規範。
- 再次比對 `../skills/lyrasoft-best-practice/references/styling/php-design-to-layout.md` 確認遵循規範。
