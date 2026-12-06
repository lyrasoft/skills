# 視覺特效與動態功能指引

## 適用範圍與注意事項

- 這裡以 Windwalker MVC SSR 搭配 TypeScript 特效為主，純 Vue / Nuxt 不用參考這裡。
- 只要有套件能用或有指定套件，就不要自己編寫 raw code 去實現特效，除非確定該需求無法用現成套件達成，或是你知道有更合適的套件。
- 所有特效都不需要考量 `prefers-reduced-motion` 設定，除非使用者明確說要處理
- 入場特效、動畫等，預設是每次滾動到都觸發，除非使用者指定只跑一次。
- 互動式特效、滑鼠觸發與懸停等等，不需要額外做開關測試按鈕，除非使用者指定。
- 滑鼠觸發的特效，如果沒有指定手機版處理方案，可以停下來詢問使用者，並提供建議。
- 如果特效需求來自 Figma，可先查詢畫布上有沒有實際製作該特效，或標註特效、說明文字、示範、prototype等，無法確定的則詢問使用者。數量多時，可先列出計畫，再執行。

## 常用套件

- 美化 Alert 優先用 sweetalert: <https://sweetalert.js.org/>
  - 內部文件: <https://lyrasoft.atlassian.net/wiki/x/voBqZ>
- 頁面滑動入場特效優先用 AOS: <https://raw.githubusercontent.com/michalsnik/aos/refs/heads/v2/README.md>
  - Luna 內建 AOS，可以用 `usAOS()` 來初始化，並用 `data-aos` 設定特效。
- 橫幅輪播優先用 Swiper: <https://swiperjs.com/>
- Toast 通知優先用 Toastify: <https://apvarun.github.io/toastify-js/>
  - 內部文件: <https://lyrasoft.atlassian.net/wiki/x/AQDJWQ>
- 收藏按鈕有 Package 可用: <https://github.com/lyrasoft/luna-favorite>
- 密碼強度功能: <https://lyrasoft.atlassian.net/wiki/x/AQDcew>
- 台灣縣市下拉選單: <https://lyrasoft.atlassian.net/wiki/x/AgBihw>

## 各類特效指引

- SSR 網站的畫面轉場: <https://lyrasoft.atlassian.net/wiki/x/AgAnbg>
- 讓元素第一次進入頁面才觸發功能: <https://lyrasoft.atlassian.net/wiki/x/BYC7Yg>
