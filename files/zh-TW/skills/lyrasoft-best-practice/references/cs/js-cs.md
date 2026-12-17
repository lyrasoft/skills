# JS / TypeScript Code Style

## 前言

LYRASOFT 以 [AirBnb Javascript Style](https://github.com/airbnb/javascript) 為主要開發規範。

本文件主要針對 AirBnb 標準作額外風格建議，請先熟讀上方的 AirBnb 風格。

## 程式縮排

- 預設參考 AirBnb 為2格縮進。
- 在 PHP 專案內時，若是寫在單一 js / ts 檔案內，必須也是 2 格。
- 但可允許 HTML 內的 inline JS 使用 4 spaces。

## 命名

- 使用 camelCase 命名： `fooBar`。
- 變數命名語意化，易於理解。
- 迴圈中的索引允許使用 `i`, `j`, `k` 作為索引變數。

## 類別

- 若沒有其他特殊需求，統一用 ES class 語法宣告類別
- Vue 環境內，優先用 composable 取代 class。

## 函式

- 匿名函式函式優先使用箭頭函式
- 除非有必要用變數裝載函數，否則函式盡量直接宣告成原生 function，並可擺在邏輯後方。
- 使用變數裝載函式時，可以考慮設定 function name，方便除錯與追蹤。

## 事件

- 優先使用事件名稱，避免使用事件屬性或函式
  - Good: `el.addEventListener('click', (e) => { ... });`
  - Bad: `el.onclick = function (e) { ... };`

## 型別

- TypeScript 專案內，請盡量使用 TypeScript 的型別定義或 generics，減少使用 any，但可用在無法預測的高變動陣列或 Record 中。
- 可自動推論的型別不需要刻意宣告，除非是聯合型別或泛型。
- 如果是純 JS 環境，可以用 JsDoc 宣告

## 原始文件

(請使用 Atlassian MCP)

- <https://lyrasoft.atlassian.net/wiki/x/K4BTbg>
