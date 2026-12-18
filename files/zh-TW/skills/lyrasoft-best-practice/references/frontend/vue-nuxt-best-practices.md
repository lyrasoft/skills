# Vue / Nuxt 最佳實踐

## 適用範圍

- 在 Windwalker 內寫的 Inline Vue or Vue SFC 皆適用
- 獨立 Vue 專案或 Nuxt / NuxtUI 專案皆適用

## Composition API

### Props

- 一般狀況優先使用 `defineProps<...>` 型別模式，並 extract props 變數，同時可設定預設值。
- 只有必要狀況，例如需要傳遞整個 props 物件時，才用 props 包裝。

### 變數與 reactive

- 引用 HTML element 優先用 `useTemplateRef` 取代 `ref`，並加上型別。
- 可用 `ref(null!)` 強制變數非空，但必須在 setup 期間初始化，否則會造成 undefined。

### 控制結構

- v-for 盡量加上 `:key`，除非無法決定怎麼選擇 key，可詢問使用者。

### 組織

- 不需要把所有變數與函數集中放置
- 依照主題、功能，可以每區有自己的變數與函數組織，用大標題註解區隔主題，單行註解區隔邏輯。
  ```ts
  // Foo Functionality
  // ------------------------------
  
  // Bar
  ...
  
  // Baz
  ...
  ```
- 事件 hook 可以在每個功能區塊內容重複，例如可以有多個 `onMounted()`
- 全頁共用變數例如 `const route = useRoute()` 可以考慮放上方

## 善用 VueUse Helpers

- 我們通常有裝 VueUse，請善用其 helpers 來簡化程式碼，例如 `useEventListener()`、`useIntervalFn()`、`useTimeoutFn()`、`useDebounceFn()`、`useThrottleFn()` 等。

