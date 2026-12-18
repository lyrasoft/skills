# Vue / Nuxt Best Practices

## Scope

- Applies to inline Vue and Vue SFC code written inside Windwalker.
- Applies to standalone Vue projects and Nuxt / NuxtUI projects.

## Composition API

### Props

- In general, prefer the `defineProps<...>` typed syntax and extract the props variable, which also allows default values to be set.
- Use props as a wrapper only when necessary, such as when the entire props object must be passed.

### Variables and reactivity

- Prefer `useTemplateRef` over `ref` for references to HTML elements, and add an explicit type.
- `ref(null!)` may be used to force a variable to be non-null, but it must be initialized during setup; otherwise it will remain undefined.

### Control structures

- Add `:key` to `v-for` whenever possible. If no suitable key can be determined, ask the user.

### Organization

- It is not necessary to place every variable and function in one central location.
- Group variables and functions by topic or feature. Separate topics with large heading comments and separate logic blocks with single-line comments.
  ```ts
  // Foo functionality
  // ------------------------------

  // Bar
  ...

  // Baz
  ...
  ```
- Lifecycle hooks may be repeated within each feature block; for example, multiple `onMounted()` hooks are acceptable.
- Page-wide variables such as `const route = useRoute()` can be placed near the top.

## Make use of VueUse helpers

- We generally have VueUse installed. Use helpers such as `useEventListener()`, `useIntervalFn()`, `useTimeoutFn()`, `useDebounceFn()`, and `useThrottleFn()` to simplify code.
