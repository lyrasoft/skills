# LYRASOFT 基準程式碼風格規範

基準規範這部份不限語言，請依照審查中的語言進行套用。除非該項目有說明適用語言，否則請套用於所有語言。

## 替每個行為與區塊加上註解

即便大多是程式碼不是人類寫的，也請盡量加上註解，讓程式碼的意圖與行為清楚，優先使用英文。

註解可以包含以下幾種類型：
- 明確切割大型區塊 scope，這種可加上長條 `------`
- 個別中小型區塊，描述他們的行為與意圖
- 複雜的邏輯或 Regex，說明原因與要解決的問題
- 可以有單純名詞的註解，通常用來標註大、中型區塊
- 詳細描述的註解用在複雜邏輯，要描述原因、目的、意圖。

```scss
// Features
// ------------------------------
.l-section--features {
    // The bg pattern
    &::after {
        background: url('...') repeat; // <-- bg image 意圖不明顯，所以加一點註解
    }
  
    header .title {} // <-- 不需要每個地方都註解
  
    // Feature Sliders <-- 一個中小型區塊，可以允許純名詞註解標註整個區塊
    .c-feature-sliders { 
      &__title {}
      &__previous {}
      &__next {}
      &__pagination {}
    }
}
```

避免：
- 過度詳細的小學生式註解
- 每行都註解

```scss
// 這裡是 header 區塊下的 logo 與導覽列

// 這裡是 1 + 2 = 3

// 這裡加上背景圖片
```

## 控制結構一律需要括號

無論任何語言，禁止單行控制結構不使用括號。

```php
// Bad
if ($foo) echo 'foo';
foreach ($items as $item) echo $item;

// Good
if ($foo) {
    echo 'foo';
}
foreach ($items as $item) {
    echo $item;
}
```

## 控制結構保持簡潔

不要在控制結構加入複雜邏輯或過長的換行，但可接受簡單易讀的案例:

```php
// Bad
foreach ([
    'foo',
    'bar',
    'baz',
    'qux',
] as $item) { ... }

// OK
foreach ([3, 7, 9, 11] as $id) { ... }

// Good
$items = [...];

foreach ($items as $item) { ... }
```

## 顯式優於隱式

舉例: 相似的邏輯不需要刻意迴圈，可以一行一行寫清楚:

```php
// Bad
foreach (['tab1', 'tab2', 'tab3'] as $tab) {
    $tabManager->createTab(id: $tab, title: ucfirst($tab), icon: 'icon-' . $tab);
}

// Good
$tabManager->createTab(id: 'tab1', title: 'Tab 1', icon: 'icon-tab1');
$tabManager->createTab(id: 'tab2', title: 'Tab 2', icon: 'icon-tab2');
$tabManager->createTab(id: 'tab3', title: 'Tab 3', icon: 'icon-tab3');
```

## 不要多重三元運算

```php
// Bad
$foo = $bar ? ($baz ? 'foo' : 'bar') : 'baz';

// Good
if ($bar) {
    $foo = $baz ? 'foo' : 'bar';
} else {
    $foo = 'baz';
}
```

## 避免在型別不清時進行操作

確保大多數物件或 assoc array 的屬性可以被追蹤與識別，型別語法優先用純 phpdoc -> psalm。

```php
// PHP 部分善用 phpdoc

/** @var FooType $foo */
$foo = $bar->getFoo(); // <-- return 可能是動態型別時

/** @var array{ id: int, title: string } $details */
$details = $baz->details; // <-- array 型別盡量寫 shape
```

```ts
// TypeScript 部分善用型別定義
interface FooType { id: number; title: string };

type ExtendedFooType = FooType & { description: string };
```
