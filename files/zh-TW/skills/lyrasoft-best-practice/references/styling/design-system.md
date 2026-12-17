# Design System 切版標準規範

Design System 頁面是切版前第一個必要步驟，用以正確規範後續切版時的樣式。

## 基本檔案結構

@../assets/assets-files-structures.md

## 步驟

### 模版檔案準備

- 切版檔案範例見公版：
  - PHP <https://raw.githubusercontent.com/lyrasoft/outsource-layout-template/refs/heads/main/entries/design-system.blade.php>
  - Vue 版本見 <https://raw.githubusercontent.com/lyrasoft/outsource-layout-template/refs/heads/main/resources/vue/DesignSystem.vue> 但我們目前不會優先使用 Vue 版本。
- 放置位置為 `views/front/page/theme/design-system.blade.php`
  - 因為 theme 會受到保護，網址要用 `/dev.php/page/theme/design-system` 打開。
- 將該頁面設為主選單第一項（無法放置時改放 Footer）
- Page 文件參考 Static Page: <https://windwalker.io/documentation/luna/content-management/page.md#static-page>

### 樣式編寫步驟

依 Figma Design System 調整元件樣式，並確認交件時符合以下項目：

- 使用 Bootstrap 5 SCSS 變數調整: `./bootstrap-scss.md`
  - 如果是深色模式版面，見: `./bootstrap-dark-mode.md`
- 不變動 Design System 版面
- 未修改的元件原封不動保留，不要移除或變動位置
- 專案專屬特殊元件建立在最下方的新區塊

## 注意事項

### CSS/JS

- 位置與引入方式見 `../assets/css-js-imports.md`
- 所有動態都不需要考量 `prefers-reduced-motion` 設定，除非使用者明確說要處理

### 圖片處理

@../assets/image-handling.md

### 版面與元件

- 未修改的 BS 元件原封不動留在原處，E2E 測試壞掉表示 SCSS 被其他地方改錯。
- 不要直接將 Bootstrap 元件HTML改掉。在原有 HTML 結構下套用樣式，專案專屬元件另建新區塊。
- 明顯為連結用的樣式，如 News、Articles 列表，預先將 `<a href="#">` 做上去，不要只有 `<div>` or `<li>` 以免真的套用連結時樣式跑掉。
  - 若擔心遭到 Code Review 回報，加上註解表示未來將加入正式連結
- 注意元件使用變數覆蓋時，不要影響到其他元件。如果設計上兩者是分開的，就應該隔離他們的覆蓋樣式。
- 可根據設計稿決定是否把某些特殊元件變體額外命名。例如：
  - 超過原本 lg size 的按鈕，可以給予一個 `btn-hero` or `btn-xl` 的 class，並在 Design System 建立新的元件變體
  - 組合多個特數樣式的元件變體，例如 `btn btn-lg rounded-pill border-top-1 shadow` 可以直接給予一個 `btn-main` or `btn-xxx` 的專屬名稱

### 圖片處理

@../assets/image-handling.md

## 驗證

- 正確使用標準 Design System blade 版面與靜態 page，不要用 MVC 或是自己編寫的版面。
- 樣式缺漏或衝突，例如以下所列，請在工作完成時回報；若該元件本來就不處理，讓它保持原樣。
  - pagination 未設計
  - 某個元件忘了設計 hover / focus / active / disabled 等常見樣式
  - 顏色對比過低，無法符合 APCA Lc 75 標準(下限 60)
  - 藉由變數修改某個元件後，可能造成其他元件壞掉
- 結束後，請使用 e2e 測試檢查頁面是否有壞掉的元件。
- 確認新增元件的樣式沒有漏掉造成原始 HTML 樣式露出

## 文件

- Blade Macro: <https://windwalker.io/documentation/framework/frontend/blade-macros.md>
- Frontend JS Flow: <https://windwalker.io/documentation/framework/frontend/javascript.md>
- Unicorn JS Flow: <https://windwalker.io/documentation/unicorn/javascript-frontend/unicorn-js.md>
- Bootstrap 5 Docs (Markdown): <https://github.com/twbs/bootstrap/tree/v5.3.9/site/src/content/docs>
- 完整內部文件入口: <https://simular-outsourcing.atlassian.net/wiki/spaces/layout/pages/>

## 原始文件

(請使用 Atlassian MCP)

- <https://simular-outsourcing.atlassian.net/wiki/x/AgCEAw>
