# Design to Code 切版與套版公用指引

## 工作類型

### 一般版面調整與修正

請優先觀看以下文件：

- `../instructions/assets.instructions.md` Asset 與編譯指引
- `../instructions/cs.instructions.md` 程式碼規範指引
- `../instructions/windwalker.instructions.md` Windwalker 開發指引
- `../skills/lyrasoft-best-practice/references/organizing/css-scss-organizing.md` CSS / SCSS 組織規範指引

### Design System

- `../skills/lyrasoft-best-practice/references/styling/design-system.md` Design System 指引

### 互動/特效/動態/進場效果等

- `../skills/lyrasoft-best-practice/references/styling/web-effect.md` Web 特效指引

## 注意是項

### Icons 與圖片

- 我們有 FontAwesome Pro 授權，通常優先採用 v6 CSS class 引入方式，請根據 figma 設計稿使用對應的 icon class，並依照 figma 設計稿的尺寸與顏色套用。
- 若設計稿使用了自訂 icon，或資訊不足以找到 FontAwesome icon，則嘗試將 icon 轉成 SVG，並放置在合適的位置。
- 引入的 CSS class set 請見 `FrontMiddleware|AdminMiddleware` 的 `fontAwesomeScript`

### Figma 切版相關

- 如果環境中尚未安裝 figma-design-to-code skill，可以請使用者安裝至 global skills，指令如下：
  ```
  npx skills@latest add figma/mcp-server-guide --skill figma-design-to-code
  ```
  如果你自己無法安裝，列出指令請使用者執行
- 使用 Figma MCP 讀取設計稿，並依照設計稿建立 SCSS 變數與元件樣式。
- 有時候，目標範圍可能是整個頁面。如果使用者指定的頁面或畫布較大，請分段讀取設計稿。如果出現異常範圍，可以詢問使用者。
- 如果發現使用者指定的設計稿與現有的 Design System 不符或者看起來是錯誤頁面，請先回報給使用者，並等待使用者確認後再進行修改。

## 驗證

- 啟用 E2E 測試，確認版面正確符合 Figma 數據。
- 確認符合 Design System 規範。
- 再次比對 `../skills/lyrasoft-best-practice/references/styling/php-design-to-layout.md` 確認遵循規範。
