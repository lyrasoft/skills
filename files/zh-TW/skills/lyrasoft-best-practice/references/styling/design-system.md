# Design System 切版標準規範

Design System 頁面是切版前第一個必要步驟，用以正確規範後續切版時的樣式。

## 步驟

### 模版檔案準備

- 切版檔案範例見公版：
  - PHP <https://raw.githubusercontent.com/lyrasoft/outsource-layout-template/refs/heads/main/entries/design-system.blade.php>
  - Vue 版本見 <https://raw.githubusercontent.com/lyrasoft/outsource-layout-template/refs/heads/main/resources/vue/DesignSystem.vue> 但我們目前不會優先使用 Vue 版本。
- 放置位置為 `views/front/page/theme/design-system.blade.php`
  - 因為 theme 會受到保護，網址要用 `/dev.php/page/theme/design-design` 打開。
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

- 如果有需要替 Design System 元件新增 ts scripts ，或者元件有需要全域 js 代碼，請不要寫在 `main.ts` 內
  - 較短的話，請使用 Blade macro 內嵌
  - 較長的應該要放置到 `resources/assets/src/{front|admin}` 內，並依照需求 import
- CSS Class 樣式命名與組織，見 [CSS / SCSS Best Practices：Class 命名與組織](../organizing/css-scss-organizing.md#class-命名與組織)

### 版面與元件

```text
Bad: 把版面改得漂亮，並移除沒用到的元件
Good: 保留原版面，只修改設計稿有處理的元件
```

**為什麼？** 後續人員需要看出哪些元件已處理、哪些未處理，版面變動會讓這份判斷失效。

```text
Bad: 未修改的 BS 元件被刪除或改寫
Good: 未修改的 BS 元件原封不動留在原處；若壞掉，表示 SCSS 被改錯
```

**為什麼？** 網站可能會有第二期、第三期修改，移除元件會造成重工。

```text
Bad: 直接覆蓋 Bootstrap 元件樣式，或刪除原有 BS 元件
Good: 繼承並修改額外樣式（見上方連結），專屬元件另建新區塊
```

## 驗證

- 樣式缺漏或衝突，例如以下，請在工作完成時回報；若該元件本來就不處理，讓它保持原樣。
  - pagination 未設計
  - 某個元件忘了設計 hover / focus / active / disabled 等常見樣式
  - 某個顏色對比過低，無法符合 WCAG 2.1 AA 標準
  - 藉由變數修改某個元件後，可能造成其他元件壞掉
- 結束後，請使用 e2e 測試檢查頁面是否有壞掉的元件。
- 確認新增元件的樣式沒有漏掉造成原始 HTML 樣式露出

## 文件

- Blade Macro: <https://windwalker.io/documentation/framework/frontend/blade-macros.md>
- Frontend JS Flow: <https://windwalker.io/documentation/framework/frontend/javascript.md>
- Unicorn JS Flow: <https://windwalker.io/documentation/unicorn/javascript-frontend/unicorn-js.md>
- Bootstrap 5 Docs (Markdown): <https://github.com/twbs/bootstrap/tree/v5.3.9/site/src/content/docs>
- 完整內部文件入口: <https://simular-outsourcing.atlassian.net/wiki/spaces/layout/pages/>
