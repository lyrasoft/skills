# CSS/JS 放置位置與引入

- 如果有需要全域 js 代碼，請不要寫在 `main.ts` 內，應該要放置到 `resources/assets/src/{front|admin}` 內，並依照需求 import
- MVC page 本身的 ts 代碼可以放在該 page 的 assets 目錄下。
- Static page 的 ts 代碼，較短可以考慮放在 Blade macro 內，較長或有重用需求，可以放在 `resources/assets/src/{front|admin}`。
- 需引入第三方套件的話，可以在該頁面直接用正常 ES import，Vite 會處理編譯問題。並可根據需要補上 `resources/assets/src/types`。 `
- CSS Class 樣式命名與組織，見 [CSS / SCSS Best Practices：Class 命名與組織](../organizing/css-scss-organizing.md#class-命名與組織)
