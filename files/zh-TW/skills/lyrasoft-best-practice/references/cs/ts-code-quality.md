# TypeScript 程式碼品質指引

## 基準規範

@./general-code-quality.md

## 優先用 for...of

```ts
// Bad
document.querySelectorAll('div').forEach((el) => { ... });

// Good
for (const el of document.querySelectorAll('div')) {...}
```
