---
applyTo: "**"
---

# CSS/SCSS 程式碼審查指引

審查 CSS/SCSS 程式碼變更、PR 或 diff 時，請遵守以下規則。

## 程式碼品質標準

@files/zh-TW/skills/lyrasoft-best-practice/references/cs/css-code-quality.md

## CSS/SCSS

### 顏色對比規定

- 若專案 instructions 沒有特別指定，請遵守 APCA Lc 75 標準(下限 60)。
- 專案若未指定 WCAG 則不以 WCAG 為審查標準。

## HTML

- 錨點 `#ancher` 連結遇到指定 base URL 時，不需要提醒，Windwalker 會自動處理前綴 path，但在 Vue / Nuxt 等環境下可以提醒。
