# TypeScript in Windwalker MVC Best Practices

這裡主要說明 TypeScript 寫在 Windwalker MVC 內時的程式碼品質與最佳實務。

不包含純 Vue SFC 或 Nuxt / Vue SPA 等完整 Vue 應用。

## Function 組織

原則上優先用原生 `function` 並向後集中

```ts
doSomething();

function doSomething() {}
```

可以用 composition 組織方式，一個區塊處理一個議題

```ts
// Flower
const flower = document.querySelector<HTMLDivElement>('.flower')!;
initFlower(flower);

function initFlower(flower: HTMLDivElement) {};

// Bird
const bird = document.querySelector<HTMLDivElement>('.bird')!;
initBird(bird);

function initBird(bird: HTMLDivElement) {};
```

## 優先使用 Unicorn 傳輸 PHP Data

See `../../../windwalker/references/knowledge/unicorn-js-script-pipeline.md`

```php
$unicornScript->data('item', $item);
```

```ts
import { data } from '@windwalker-io/unicorn-next';

const item = data<FooItem>('item');
```

## 型別

## AJAX 盡量對回傳資料使用型別，避免使用 `any` 或 `unknown`

Windwalker 具有 JSON API 格式 <https://windwalker.io/documentation/framework/core-concepts/api-systems/json-api.md>

回傳格式為:

```ts
{
  "status": number,
  "message": string,
  "data": any,
  "success": boolean,
  "code": string
}
```

可以善用 Unicorn 的 `ApiReturn` 型別，或是自訂型別。

```ts
import type { FooItem } from '~js/types/entity';
import { ApiReturn, useHttpClient } from '@windwalker-io/unicorn-next';

const { post } = useHttpClient();

const res = await post<ApiReturn<FooItem>>('@some_ajax/foo', { id: 123 });

if (res.success) {
  const item = res.data.data;
}

res.data.success;
res.data.message;
res.data.data;
res.data.code;
res.data.status;
```

### Type Generations

lyrasoft/toolkit 提供以下指令自動產生 TypeScript interface

```bash
./windwalker type:entity {Entity}
./windwalker type:data {Data}
./windwalker type:enum {Enum}
```

可以用 `--help` 或從 vendor 內的原始碼觀看如何正確使用

預設會放到 `resources/assets/src/types/{type}` 下面

如果 ts 專案在 `app/` 目錄內，可以用第二個參數指定位置，或是在 `.env.base` 內加上以下 env 變數，以後就不用手動指定 dest 了

```dotenv
# Type
TOOLKIT_TYPE_GEN_DEST=app/src/types
```

## HTML Select

- `for ... of` 優先於 `.forEach()`
- 盡量加上型別標註 `document.querySelector<HTMLSelectElement>('...')`
- 確認一定存在的元素可以用 `!` 斷言，例如 `document.querySelector<HTMLSelectElement>('...')!`
- 不要對 element 使用不存在的屬性或方法，例如 `button.href = ''`

## HTML 呼叫 JS

- 優先用 Unicorn `useMacro()` 處理 <https://windwalker.io/documentation/unicorn/javascript-frontend/basics/macros.md>
- HTML 內可用 `onclick="u.{macroFunName}(...)"` 呼叫 Unicorn macro function
- 大型頁面建議直接用 Vue 製作，不要寫過度複雜的 typescript

## 外部 npm 套件

- 如果外部套件有原生 TS 宣告，可直接 import
- 如果沒有原生 TS 宣告，先嘗試安裝 `@types/{package}`
- 如果沒有 `@types/{package}`，或者該套件必須用 `<script>` or `$asset->js()` 載入，依照使用到的功能自己在 `resources/assets/src/types/` 裡面補上型別宣告 

```ts
// In global.d.ts
import someGlobal from 'some-package';

declare global {
  // 既有的 Module 採用 UMD 載入時的宣告方式
  const some: typeof someGlobal;

  // 手動宣告全域物件
  const SomeUmdPackage: {
    hello: (name: string) => void;
    // ...
  }
  
  // more...
}

// 既有 JS Module 但沒有 @types 時，宣告要放在獨立的 {module}.d.ts
declare module 'module-name' {
    export interface SomeModule {
    }
}
```
