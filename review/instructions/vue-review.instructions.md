---
applyTo: "**"
---

# Vue 審查指引

## 元件盡量單一職責

如果元件出現大量 if else 包裹重複的部分，建議改用 composition 模式

Bad

```vue
<template>
    <div>
        <template v-if="isA">
            大量重複 Code
            <componantA />
        </template>
        <template v-else-if="isB">
            大量重複 Code
            <componantB />
        </template>
    </div>
</template>
```

Good

```
ComponentAWrapper.vue
|-- ComponantCore.vue
|-- ComponantA.vue

ComponentBWrapper.vue
|-- ComponantCore.vue
|-- ComponantB.vue
```

