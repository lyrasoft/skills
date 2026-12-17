# CSS / SCSS / BEM 品質 Best Practice

<!-- TOC -->
* [CSS / SCSS / BEM 品質 Best Practice](#css--scss--bem-品質-best-practice)
    * [HTML 結構常見錯誤](#html-結構常見錯誤)
        * [頁面包覆用 class 本身不要有樣式](#頁面包覆用-class-本身不要有樣式)
        * [不要把 div, span 或 icon 當成按鈕](#不要把-div-span-或-icon-當成按鈕)
        * [`label` 要可以點擊觸發 `input`](#label-要可以點擊觸發-input)
        * [文章內文盡量不要用 class 下樣式](#文章內文盡量不要用-class-下樣式)
    * [CSS 樣式常見錯誤](#css-樣式常見錯誤)
        * [不要對基本元素直接下樣式](#不要對基本元素直接下樣式)
        * [不要把 Bootstrap 已有的樣式全部手寫到 CSS 內覆蓋](#不要把-bootstrap-已有的樣式全部手寫到-css-內覆蓋)
        * [不要重複貼上可共用的樣式](#不要重複貼上可共用的樣式)
    * [Bootstrap 常見錯誤](#bootstrap-常見錯誤)
        * [不要塞大量的變數到 theme-colors 中](#不要塞大量的變數到-theme-colors-中)
        * [非共用樣式不要直接修改 BS 內建的class](#非共用樣式不要直接修改-bs-內建的class)
        * [不要把 `col` 下在元件本體上](#不要把-col-下在元件本體上)
        * [全版 div 不需要 col-12](#全版-div-不需要-col-12)
        * [新按鈕類型，不要全部自己重寫](#新按鈕類型不要全部自己重寫)
        * [表單 input (或任何元件)不要大幅修改 HTML 結構](#表單-input-或任何元件不要大幅修改-html-結構)
        * [用太多 me-\* 設定間距](#用太多-me--設定間距)
        * [區塊上下間距常常忘了設定](#區塊上下間距常常忘了設定)
    * [BEM 命名風格常見錯誤](#bem-命名風格常見錯誤)
        * [不要整頁或整個大區塊都是同一個 block](#不要整頁或整個大區塊都是同一個-block)
        * [Block 不要向下伸進迴圈](#block-不要向下伸進迴圈)
        * [不要跨 block 使用 element](#不要跨-block-使用-element)
        * [element 上層一定要有 block](#element-上層一定要有-block)
        * [不要多重層次](#不要多重層次)
<!-- TOC -->

## HTML 結構常見錯誤

### 頁面包覆用 class 本身不要有樣式

錯誤

```scss
// `view-about` 對整個頁面的 CSS 感染，後續無法更換 scope 名稱。
// 另外內部的區塊過度濫用 BEM elements，無法跨頁面共用。
.view-about {
  padding: 3rem;
  background: white;

  &__header {}

  &__title {}

  &__body {}

  &__content {}
}
```


正確

```scss
// 讓包覆的 scope 本身獨立，不要感染整個頁面的 class。
// 內部每個區塊的命名也獨立，才能跨頁面共用。
.view-about {
  // 自己編寫的內層 content body 包覆
  .l-page-about {
    padding: 3rem;
    background: white;
  
    .l-header {}
  
    .l-sub-title {}
  
    .l-page-body {}
  
    .l-content {}
  }
}
```

### 不要把 div, span 或 icon 當成按鈕

按鈕必須是 `a` or `button`，不要用 div 或 span 當作按鈕

錯誤

```html
<!-- Bad -->
<div><span class="far fa-star" data-task="favorite" style="cursor: pointer"></span></div>

<!-- Good -->
<a href="javascript:void(0)" data-task="favorite"><span class="far fa-star"></span></a>
<button type="button" data-task="favorite"><span class="far fa-star"></span></button>
```

### `label` 要可以點擊觸發 `input`

label 應該要有 `for` to input `id`

```html
<div class="form-group">
    <label for="input-name">Name</label>
    <input id="input-name" type="text" name="name" value="" />
</div>
```

### 文章內文盡量不要用 class 下樣式

部落格文章、新聞文章等，或靜態頁面如關於我們、隱私條款，如果是純文章形式，用 css 去控制 `p, ul, ol, img` 等樣式，不使用任何 class。這樣之後才能正常更換內文。

Bad:

```html
<div class="article-content">
    <p class="article-paragraph">...</p>
    <h2 class="mb-4">Title</h2>
    <ol class="detail-list">
      <li class="detail-list__item pl-2">...</li>
    </ol>
</div>
```

Good:

```html
<div class="article-content">
    <p>...</p>
    <h2>Title</h2>
    <ol>
      <li>...</li>
    </ol>
</div>
```

```scss
.article-content {
  p {
    margin: // ...;
  }

  h1, h2, h3, h4, h5, h6 {
    // ...
  }

  ol, ul {
    li {
      padding-left: ...;
    }
  }
}
```


## CSS 樣式常見錯誤

### 不要把 Bootstrap 已有的樣式全部手寫到 CSS 內覆蓋

錯誤: 不要大量覆蓋 BS 原有的樣式

```scss
.btn {
  border-radius: 12px;
}

.btn-primary {
  background-color: $orange;
  --bs-color: white;
  &:hover {
    background-color: darken($orange, 5%);
  }
}

.btn-dark {
  border: none;
  border-radius: 2px;
  padding: 20px;
  opacity: 0.2;
  background: $dark;
  color: white;
  transition: all .3s ease-in-out;
  &.active {
    opacity: 1;
    background: $primary;
    box-shadow: 0 12px 16px rgba(59, 88, 24, 0.25);
  }
  &:hover {
    opacity: 1;
  }
  @media (max-width: 426px) {
    padding: 16px 12px;
  }
}

.card {
  border-radius: 12px;
  padding: 20px;
}
```

正確: 樣式都用變數調整，只覆蓋特殊樣式

```scss
// btn 本身的 background / color 要在 _variables.scss 內定義
.btn-dark {
  transition: all .3s ease-in-out; // 不屬於 BS 可以設定的 CSS 才手寫
  &:hover {
    opacity: 1;
  }
}
```


```scss
// _variables.scss

$border-radius: 12px;

$primary: $orange;
$dark: $gray-900;

$input-btn-padding-y: 20px;

$card-spacer-x: 20px;
$card-spacer-y: 20px;
```

### 不要重複貼上可共用的樣式

錯誤

每一頁都重複使用相同的樣式，但複製貼上

```scss
// Lesson page
.c-lesson-card {
  border: 1px dashed rgba(0,0,0,.125);
  border-radius: 0.25rem;
  box-shadow: 0 5px 20px rgb(0 0 0 / 7%);
  padding: 15px;
}

// Article page
.c-article-card {
  border: 1px solid rgba(0,0,0,.125);
  border-radius: 0.25rem;
  box-shadow: 0 5px 20px rgb(0 0 0 / 7%);
  padding: 12px;
}

// Teacher page
.c-teacher-card {
  border: 1px solid rgba(0,0,0,.125);
  border-radius: 20px;
  box-shadow: 0 5px 20px rgb(0 0 0 / 7%);
  padding: 15px;
}
```

正確

編寫共用 class，各個繼承的元件修改自己需要的地方就好

```scss
// Global _card.scss
.c-std-card {
  border: 1px solid rgba(0,0,0,.125);
  border-radius: 0.25rem;
  box-shadow: 0 5px 20px rgb(0 0 0 / 7%);
  padding: 15px;
}

// Lesson page
.c-lesson-card {
  border: 1px dashed rgba(0,0,0,.125);
}

// Article page
.c-article-card {
  padding: 12px;
}

// Teacher page
.c-teacher-card {
  border-radius: 20px;
}
```

## Bootstrap 常見錯誤

### 不要塞大量的變數到 theme-colors 中

錯誤

將所有顏色都塞到 theme-colors 中，由於 theme-colors 會複製到所有元件內，將導致編譯的 CSS 過度肥大

```scss
$theme-colors: map-merge($theme-colors, (
  'primary-900': $primary-900,
  'primary-700': $primary-700,
  'primary-500': $primary-500,
  ...

  'category-purple': $category-purple,
  'category-orange': $category-orange,
  'category-green': $category-green,
  ...

  'category-purple-light': $category-purple-light,
  'category-orange-light': $category-orange-light,
  'category-green-light': $category-green-light,
  ...
```


正確

只追加必要的幾個常用顏色

```scss
$theme-colors: map-merge($theme-colors, (
  'orange': $orange-500,
  'primary-light': $primary-300
  'primary-dark': $primary-900,
  ...
```

其他顏色，可以放到 `$colors` 內，會產生 CSS 變數可以使用

```scss
$colors: map-merge($colors, (
  'primary-900': $primary-900,
  'primary-700': $primary-700,
  'primary-500': $primary-500,
  ...

  'category-purple': $category-purple,
  'category-orange': $category-orange,
  'category-green': $category-green,
  ...

  'category-purple-light': $category-purple-light,
  'category-orange-light': $category-orange-light,
  'category-green-light': $category-green-light,
  ...
  )
)

// ...

.category-folder {
  background: var(--bs-category-purple)
}
```


### 非共用樣式不要直接修改 BS 內建的class

錯誤

特定區塊專屬的樣式，不要直接寫在內建標準 class 上，會造成全域污染

```scss
.mb-lg-3 {
  color: red;
  border: 1px solid blue;
}
```

正確

另外命名專屬的 class

```scss
.c-tag-badge {
  color: red;
  border: 1px solid blue;
}
```

所有元件共用的樣式，才可以寫在 BS class 上，例如

```scss
.btn {
  font-family: ...;
  border-bottom: ...;
  box-shadow: ...;
} 
```

### 新按鈕類型，不要全部自己重寫

錯誤

很多人碰到超大型或超小型按鈕，會整個自己重寫一遍，命名也沒有規範 (本規範適用於所有元件)

```scss
.btn-custom-big {
  // 錯誤: 寫死長寬
  width: 200px;
  height: 60px;

  // 錯誤: 因為寫死長寬故意再用 flex 讓文字置中，不然會偏掉
  display: flex;
  align-items: center;
  justify-content: conter;

  // 錯誤: 全部樣式手刻
  background: $primary;
  color: white;
  border-radius: 15px;
  border: none;
  &:hover {
   background: #123456;
  }
}
```

正確

如果要增加一個大型或小型按鈕，請繼承原本的 btn 然後用對應的 padding 控制長寬即可

```scss
// 或 btn-hero
.btn-xl {
  padding: 1.75rem 1.25rem;
}

.btn-xs {
  padding: .5rem .25rem;
}
```

如果要增加一個不同顏色的按鈕，或者形狀特殊的按鈕，請善用 BS 內建 mixin

```scss
.btn-special {
  @include button-variant(#581493);
}
```

例外:

特殊用途、只有用到 1-2 次的特殊造型按鈕、或頁面內的獨立樣式，那麼就可以直接寫死樣式

```scss
.btn-contact-cta {
  --bs-btn-bg: white;
  --bs-btn-color: var(--bs-primary);
}
```

### 表單 input (或任何元件)不要大幅修改 HTML 結構

(本項適用於所有元件)

錯誤

```html
// BS 原本的樣式
<div class="form-group mb-4">
  <label for="..." class="form-label">Email</label>
  <input id="..." type="email" class="form-control">
</div>

// 有些人會大改樣式
<div class="custom-input">
  <label for="..." class="custom-input__label">Email</label>
  <input id="..." type="email" class="custom-input__control">
</div>
```

正確

基本上來說，請盡量維持原本的 BS HTML 結構

```html
// BS 原本的樣式
<div class="form-group mb-4">
  <label for="..." class="form-label">Email</label>
  <input id="..." type="email" class="form-control">
</div>

// 有特殊造型的 input 允許做改造
<div class="input-password mb-4">
  <label for="..." class="form-label">Email</label>
  <div class="input-group">
    <input id="..." type="password" class="form-control">
    <span class="far fa-eye input-password-toggle"></span>
  </div>
</div>
```

如果今天有特殊樣式的表單，有兩種做法

一是增加 class 做修改

```html
<input id="..." type="text" class="form-control std-input">
<select id="..." type="text" class="form-select std-input">

// CSS
.form-control.std-input {
  //
}

.form-select.std-input {
  //
}
```

二是包裹在特定 class 下

```html
<form class="form-std">
  <input id="..." type="text" class="form-control">
  <input id="..." type="text" class="form-control">
  <input id="..." type="text" class="form-control">
</form>
```

這樣就可以維持基礎表單樣式與特殊表單樣式

## BEM 命名風格常見錯誤

### 不要整頁或整個大區塊都是同一個 block

錯誤

整頁都是 `home` ，完全失去切分 block 的意義

```html
<div class="home container">
    <div class="home__section1">
        <div class="home__sidebar">
            <div class="home__latest-articles">
            </div>
        </div>
        <div class="home__body">
            <div class="home__news-item-list">
                <div class="home__news-item">
                    <img class="home__news-item-image" src="...">
                    <div class="home__news-item-text">...</div>
                </div>
                <div class="home__news-item">...</div>
                <div class="home__news-item">...</div>
            </div>
        </div>
    </div>
</div>
```

正確

依照用途與區塊，正確認清 block / element 的區別。例如 news-list 與 news-item 就從頭開始新的 block，不要整個全部都是 `news__` 這樣你要複製去別的地方用會很難

```html
<div class="home-page container">
    <div class="news"> <-- Block
        <header class="news__header">
            <h1>Title</h1>
        </header>
        <div class="news__sidebar">
        </div>
        <div class="news-list"> <-- Block
            <div class="news-item"> <-- Block
                <img class="news-item__img" src="..." alt="...">
                <div class="news-item__text">...</div>
            </div>
            <div class="news-item">
                <img class="news-item__img" src="..." alt="...">
                <div class="news-item__text">...</div>
            </div>
            <div class="news-item">
                <img class="news-item__img" src="..." alt="...">
                <div class="news-item__text">...</div>
            </div>
        </div>
    </div>
</div>
```

錯誤：同樣的，區塊也不要全部都是一個 block。例如 `l-x-sidebar`，也不要下面都是 elements。這樣每個 element 也無法自己向下延伸，也無法與他人共用。

```scss
.l-x-sidebar {
  &__title {}
  
  &__menu {}
  
  &__notice {}
}
```

正確：只有依附在 block 的項目才作為 element。

```scss
.l-x-sidebar {
  // 這些是不可拔除的元素
  &__title {}
  &__icon {}
  &__overlay {}

  // 這個 menu 是一個新的 block，有他自己的 elements
  .l-x-sidebar-menu {
    &__header {}
    
    // 不伸進迴圈，menu item 獨立 block
    .c-menu-item {}
  }
  
  .l-x-sidebar-notice {} // <-- 這個 notice 也是一個新的 block
}
```

### Block 不要向下伸進迴圈

這樣會造成頁面重構時的困難

錯誤

```html
<div class="l-lesson-list">
    @foreach($leesons as $lesson)
    <div class"l-lesson-list__item"> <-- 不要伸入迴圈
        <h3 class="l-lesson-list__title">{{ $lesson->getTitle() }}</h3>
        ...
    </div>
    @endforeach
</div>
```

正確

```html
<div class="l-lesson-list">
    @foreach($leesons as $lesson)
    <div class"c-lesson-item"> <-- 迴圈內開始一個新的 block
        <h3 class="c-lesson-item__title">{{ $lesson->getTitle() }}</h3>
        ...
    </div>
    @endforeach
</div>
```


### 不要跨 block 使用 element

不要讓兩個 block 的層級交錯

不好

```
<div class="main-section">
    <header class="header">
        <div class="main-section__title"> <-- 出現交錯
            <a class="header__link" href="...">
            </a>
        </div>
    </header>
</div>
```

好

```
<div class="main-section">
    <header class="header">
        <div class="header__title">
            <a class="header__link" href="...">
            </a>
        </div>
    </header>
</div>
```


### element 上層一定要有 block

不要憑空開始一個 element

錯誤

```
<div class="main-section">
    <header class="header__wrapper">
        <div class="header__title">
            <a class="header__link" href="...">
            </a>
        </div>
    </header>
</div>
```

正確

```
<div class="main-section">
    <header class="header">
        <div class="header__inner">
            <a class="header__link" href="...">
            </a>
        </div>
    </header>
</div>
```


### 不要多重層次

不要用兩個以上的 `__` 做多重層次

錯誤

```
<div class="main-section">
    <header class="header">
        <div class="header__title">
            <a class="header__title__link" href="...">
            </a>
        </div>
    </header>
</div>
```

正確

直接分成兩個不同 element

```
<div class="main-section">
    <header class="header">
        <div class="header__title">
            <a class="header__link" href="...">
            </a>
        </div>
    </header>
</div>
```

或另外開始一個新 block

```html
<div class="main-section">
    <header class="header">
        <div class="header__title">
            <a class="header-link" href="...">
            </a>
        </div>
    </header>
</div>
```

## 原始文件

(請使用 Atlassian MCP)

- <https://lyrasoft.atlassian.net/wiki/x/EIAiZ>
- <https://simular-outsourcing.atlassian.net/wiki/x/1oAO>
