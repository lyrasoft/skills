# JavaScript in a LYRASOFT Package

## Requirements

- Use this workflow for Windwalker 4.2 and later.
- Keep JavaScript sources and build configuration under `assets/`.
- Replace `flower` and example dependencies with the actual package name and requirements.
- Use the [legacy asset-link approach](#legacy-asset-link) only for existing projects that require it.

## Build setup

Use the following `assets/package.json` scripts:

```json
{
  "name": "@lyrasoft/flower",
  "private": true,
  "scripts": {
    "dev": "vite build --mode development --watch",
    "build": "vite build --mode development",
    "build:prod": "vite build",
    "watch": "vite build --watch --mode development",
    "upgrade": "yarn up '**' -R"
  },
  "devDependencies": {}
}
```

Install `vite` and `unplugin-dts` as development dependencies. Add `@windwalker-io/unicorn-next` and Vue tooling only when required. Declare externalized runtime dependencies in `dependencies`; keep build tools and bundled dependencies in `devDependencies`.

Use this Vite configuration as the baseline:

```typescript
import { resolve } from 'node:path';
import dts from 'unplugin-dts/vite';
import { defineConfig } from 'vite';

export default defineConfig({
  base: './',
  build: {
    lib: {
      entry: 'src/index.ts',
      formats: ['es'],
    },
    rollupOptions: {
      external: [
        '@windwalker-io/unicorn-next',
        '@lyrasoft/ts-toolkit',
        /^@lyrasoft\/ts-toolkit\//,
        'bootstrap',
        'vue',
      ],
      output: {
        format: 'es',
        entryFileNames: '[name].js',
        chunkFileNames: 'chunks/[name].js',
        assetFileNames: (assetInfo) => {
          if (assetInfo.originalFileNames?.[0] === 'style.css') {
            return 'flower.css';
          }

          return 'assets/[name][extname]';
        },
      },
    },
    outDir: 'dist',
    emptyOutDir: true,
    sourcemap: true,
    minify: false,
  },
  plugins: [
    dts({
      tsconfigPath: resolve('./tsconfig.json'),
      bundleTypes: true,
    }),
  ],
});
```

Requirements:

- Keep `external` aligned with runtime imports. Common shared externals are `@windwalker-io/unicorn-next`, `@lyrasoft/ts-toolkit`, `bootstrap`, and `vue`.
- Declare each external runtime dependency in `dependencies`.
- Set output naming to the package's public paths; include `[extname]` for assets with different extensions.
- Set `bundleTypes: false` if declaration bundling conflicts.
- Write public types in `.ts` files and export them from `src/index.ts`; do not use `.d.ts` files as type sources.
- Include Vue files and configure `@vitejs/plugin-vue` only when the package uses Vue.

When using Vue single-file components, add:

```typescript
import vuePlugin from '@vitejs/plugin-vue';

// Add to plugins:
vuePlugin({
  features: {
    prodDevtools: true,
  },
  template: {
    compilerOptions: {
      preserveWhitespace: false,
      whitespace: 'preserve',
    },
  },
}),
```

Use this `tsconfig.json` pattern:

```json
{
  "extends": ["@windwalker-io/unicorn-next/tsconfig.js.json"],
  "include": ["src/**/*.ts", "src/**/*.vue", "vite.config.ts"],
  "exclude": ["node_modules/**/*"],
  "compilerOptions": {
    "types": ["reflect-metadata"]
  }
}
```

If `vite.config.ts` requires a separate TypeScript configuration, use `tsconfig.node.json`:

```json
{
  "include": ["./vite.config.ts"],
  "compilerOptions": {
    "target": "esnext",
    "module": "esnext",
    "moduleResolution": "nodenext",
    "skipLibCheck": true,
    "types": ["reflect-metadata"]
  }
}
```

Run `yarn dev` in `assets/`; output goes to `assets/dist/`.

## Dependencies and duplicate packages

- Externalize shared or large runtime dependencies. Bundle small, package-private utilities when appropriate.
- Keep host-provided packages such as Vue external when the host application supplies them.
- Use `resolve.dedupe` only for confirmed local-development duplicates; resolve dependency or version conflicts in the package.

```typescript
resolve: {
  dedupe: ['vue', 'bootstrap', '@windwalker-io/unicorn-next'],
}
```

## Public entry points

- Export public functions and types from `src/index.ts`.
- Use dynamic imports for independently loaded features.
- Pass required selectors and options through exported functions.
- Keep required initialization reachable through an exported function, promise, or symbol; do not rely on unreferenced top-level side effects.
- Import and call the required export from the consuming application's TypeScript entry point.

```typescript
export function useFlower(): Promise<typeof import('./flower')> {
  return import('./flower');
}

export async function useFlowerEditor() {
  const { createFlowerEditor } = await import('./flower-editor');

  return createFlowerEditor();
}
```

```typescript
export type * from './types';
```

## Package metadata

Match package metadata to generated files. For `src/index.ts` emitting `dist/index.js`:

```json
{
  "name": "@lyrasoft/flower",
  "type": "module",
  "main": "dist/index.js",
  "module": "dist/index.js",
  "types": "dist/index.d.ts"
}
```

For multiple public entry points, declare an `exports` map and ensure every JavaScript and declaration path exists in `dist/`.

## Windwalker asset registration

Register package assets under `extra.windwalker.assets.vendors` in `composer.json`, preserving existing entries:

```json
{
  "extra": {
    "windwalker": {
      "assets": {
        "vendors": {
          "@lyrasoft/flower": "portal:./vendor/lyrasoft/flower/assets"
        }
      }
    }
  }
}
```

Run `./windwalker asset:sync` or `composer install`, then run `yarn` in the host application. Import the package by its npm name. During development, run the package's `yarn dev` or `yarn watch` in `assets/` alongside the host application's dev server.

Add the vendor name to `installVendors()` when the host must expose package CSS, fonts, or other assets to the browser.

### Legacy asset-link

For existing projects requiring the legacy flow, configure:

```json
{
  "extra": {
    "windwalker": {
      "assets": {
        "link": "assets/"
      }
    }
  }
}
```

Use `~vendor` for TypeScript imports or `@vendor` for browser imports:

```typescript
import { useFlower } from '~vendor/lyrasoft/flower/dist';
import('@vendor/lyrasoft/flower/dist/index.js');
```

## Vue

- Keep app creation and mounting behind an exported initializer.
- Load the Vue feature through a dynamic import from `src/index.ts`.
- Type props as `Record<string, unknown>` unless a package-specific type is available.

```typescript
import { createApp } from 'vue';
import FlowerApp from './FlowerApp.vue';

export function init(
  selector: string | Element,
  props?: Record<string, unknown>,
) {
  return createApp(FlowerApp, props).mount(selector);
}
```

## Source imports and overrides

- Prefer package-name imports after vendor registration. Use relative imports to `assets/dist/` only during local setup.
- Import package `src/` directly only when host aliases and TypeScript settings resolve and compile it.
- For full source overrides, install `assets/src/**/*` into the host project and rebuild there.
- Expose extension points for targeted overrides; do not instruct consumers to edit generated bundles.

```php
$installer->installFiles(
    static::path('assets/src/**/*'),
    'resources/assets/src/flower',
    'assets'
);
```

## CSS and SCSS

- Inline and inject a stylesheet only when it always accompanies its JavaScript feature.
- Build separately loadable stylesheets as independent CSS assets.

```typescript
import css from '../../scss/field/file-drag.scss?inline';
import { injectCssToDocument } from '@windwalker-io/unicorn-next';

async function init() {
  injectCssToDocument(css);
}

export const ready = init();
```

## Verification

- [ ] `yarn build` and `yarn build:prod` succeed from `assets/`.
- [ ] `main`, `module`, `types`, and `exports` paths match files in `assets/dist/`.
- [ ] Public types are exported and present in generated declarations.
- [ ] External runtime dependencies are declared in `dependencies`.
- [ ] The host imports the public entry and explicitly calls required initializers.
- [ ] Vue tooling, aliases, CSS outputs, and dedupe settings are included only when required.

## Extra Documentation

- [Windwalker Package JavaScript guide](https://windwalker.io/documentation/framework/packages/package-javascript.md)
- [LYRASOFT package JavaScript guide](https://lyrasoft.atlassian.net/wiki/x/DACsgQ)
