# LYRASOFT 基準程式碼風格規範

基準規範這部份不限語言，請依照審查中的語言進行套用。除非該項目有說明適用語言，否則請套用於所有語言。

## 明確寫清楚



## 避免塞邏輯在單行

一行一行將邏輯寫清楚，不需要節省變數，除非是簡易邏輯:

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

相似的邏輯不需要刻意迴圈，可以一行一行寫清楚:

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
