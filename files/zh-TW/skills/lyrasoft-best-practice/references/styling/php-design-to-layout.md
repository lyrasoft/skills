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
    - Blade macro 參考 <https://windwalker.io/documentation/framework/frontend/blade-macros.md>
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
- 可開啟 E2E 測試，確認版面正確符合 Figma 數據。
