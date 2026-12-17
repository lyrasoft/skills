# JS / TypeScript Code Style

## Introduction

LYRASOFT uses the [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript) as its primary development standard.

This document adds style recommendations to the Airbnb standard. Read the Airbnb guide above first.

## Code indentation

- Follow Airbnb's two-space indentation by default.
- In PHP projects, standalone JS / TS files must also use two spaces.
- Four spaces are acceptable for inline JS in HTML.

## Naming

- Use camelCase, for example `fooBar`.
- Use meaningful variable names that are easy to understand.
- Loop indexes may use `i`, `j`, and `k`.

## Classes

- Unless there is a specific requirement, declare classes with ES class syntax.
- In Vue environments, prefer composables over classes.

## Functions

- Prefer arrow functions for anonymous functions.
- Unless a function must be assigned to a variable, prefer a `function` declaration, which can be placed after the logic that calls it.
- When assigning a function to a variable, consider naming it to make debugging and tracing easier.

## Events

- Prefer registering listeners by event name over using event properties or handler functions.
  - Good: `el.addEventListener('click', (e) => { ... });`
  - Bad: `el.onclick = function (e) { ... };`

## Types

- In TypeScript projects, prefer TypeScript type definitions or generics and minimize the use of `any`. It may be used in highly variable arrays or `Record` types whose shape cannot be predicted.
- Types that can be inferred do not need explicit declarations, except for union types or generics.
- In a pure JS environment, use JSDoc to declare types.

## Original sources

(Use Atlassian MCP)

- <https://lyrasoft.atlassian.net/wiki/x/K4BTbg>
