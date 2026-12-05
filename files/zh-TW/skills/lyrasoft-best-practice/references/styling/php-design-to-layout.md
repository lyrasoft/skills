# 設計稿轉程式（切版）工作說明

## 適用範圍

- 這邊以 PHP / Windwalker / Bootstrap / Blade 切版為例
- 若是本地單頁 Vue + Bootstrap 相關切版也包含。
- Nuxt / Vue SPA 等完整 Vue 應用則不包含在內。

## 參考文件

- 正確使用 Bootstrap SCSS & Utilities Classes: `./bootstrap-scss.md`
- CSS / SCSS 組織規範指引: `./../organizing/css-scss-organizing.md`

## 基本結構

如果專案是 Windwalker 專案

- Blade 模版檔案
  - 主要共享模版檔案放置在 `/views` 目錄下，包含頁面框架、元件等。
    - 前台版面放在 `/views/global` 下面，包含 body / header / footer / layout 等。
  - 各 MVC 頁面檔案放在 `/src/Module/{Stage}/{Subject}/views` 目錄下，但初期切版不放這裡。
  - 靜態頁面放在 `/views/front/page/{aaa/bbb}` 下，對應網址會是 `page/{aaa/bbb}` 。
    - `/views/front/page/theme/` 是受到保護的目錄，要啟用 `dev.php/` 才看的到，通常用於初期切版檔案放置。
- CSS / SCSS 檔案
  - 主要共享 CSS / SCSS 檔案放置在 `/resources/assets/scss` 目錄下，包含元件樣式、版面樣式等。
  - 各 MVC 頁面 CSS / SCSS 檔案放在 `/src/Module/{Stage}/{Subject}/assets/` 目錄下。
  - 靜態頁面沒有自己的 assets 目錄，可以考慮先用 Blade macro 或放在 `/assets/scss/front/page/` 下。
- Images 檔案
  - Images 檔案放置在 `/resources/assets/images` 目錄下，包含元件圖片、版面圖片等。
  - 依照頁面或 MVC 結構切分子目錄
    - 前台頁面 `/resources/assets/images/front/{aaa/bbb}/` 下。
    - 後台頁面 `/resources/assets/images/admin/{aaa/bbb}/` 下。
    - 共用圖片如 icons / logos: `/resources/assets/images/global/` 下。
  - 引入 Images 時請使用 `$asset->path('~/images/...')` 取得正確路徑，見 `../../../windwalker/references/knowledge/frontend-and-assets.md`

## 工作流程

- 使用者會指定一個頁面的 Figma 設計稿，並提供給你切版。
- 可以從專案現有的 `design-system` 頁面取得可用元件資訊，以及 SCSS 檔案中取用共用樣式。
- 你需要依照設計稿，將頁面切成 Blade 模版檔案，放置在正確位置，並將樣式寫在 SCSS 檔案中。
- 將圖片抽取出來放置到合適的位置，依照其功能正確命名，不要使用亂數編碼。

## 注意事項

### CSS/JS

- 如果有需要全域 js 代碼，請不要寫在 `main.ts` 內，應該要放置到 `resources/assets/src/{front|admin}` 內，並依照需求 import
- MVC page 本身的 ts 代碼可以放在該 page 的 assets 目錄下。
- Static page 的 ts 代碼，較短可以考慮放在 Blade macro 內，較長或有重用需求，可以放在 `resources/assets/src/{front|admin}`。
- 需引入第三方套件的話，可以在該頁面直接用正常 ES import，Vite 會處理編譯問題。並可根據需要補上 `resources/assets/src/types`。 `
- CSS Class 樣式命名與組織，見 [CSS / SCSS Best Practices：Class 命名與組織](../organizing/css-scss-organizing.md#class-命名與組織)

### Design System 合規

- 如果 Design System 有提供專屬元件，可優先採用，並依照頁面需求延伸樣式。
- 非必要不要把 Design System 元件改掉，或全域覆蓋，有疑問時可以詢問使用者。
- 如果發現明顯是 Design System 的錯誤，請回報給使用者，並等待使用者確認後再進行修改或發送新 Issue。
- Design System 未覆蓋的樣式或元件，先獨立包在頁面 scope 內編寫，但可詢問使用者是否要加入到 Design System 內建立專屬元件。

## 驗證

- 結束後，請使用 e2e 測試檢查頁面是否有壞掉的版面或不符合設計稿之處。
- 如果本次工作範疇包含 RWD 或手機版，請同時檢查各版面寬度顯示狀態。
- 確認樣式正確符合 Design System 規範，並且沒有覆蓋到原有的元件樣式，也正確重用或延伸 Design System 提供的專用元件。

## 參考文件

- Blade Macro: <https://windwalker.io/documentation/framework/frontend/blade-macros.md>
- Windwalker JS Flow: <https://windwalker.io/documentation/framework/frontend/javascript.md>
- Unicorn JS Flow: <https://windwalker.io/documentation/unicorn/javascript-frontend/unicorn-js.md>
