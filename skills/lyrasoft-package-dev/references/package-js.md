# JavaScript in a LYRASOFT Package

## Requirements

- Use this workflow for Windwalker 4.2 and later.
- Put package JavaScript sources and build configuration under `assets/`.
- Replace `flower` and example dependencies with the actual package name and requirements.

## 1. Set up the assets workspace

Use this layout:

```text
assets/
├── package.json
├── tsconfig.json
├── vite.config.ts
└── src/
    └── index.ts
```

Set `assets/package.json`:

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

From `assets/`, install:

```shell
yarn install
yarn add vite unplugin-dts --dev
```

Install optional tools as needed:

```shell
yarn add @windwalker-io/unicorn-next --dev
yarn add vue @vitejs/plugin-vue --dev
```

- Put externalized runtime dependencies in `dependencies`.
- Put build tools and dependencies bundled into the output in `devDependencies`.

## 2. Configure Vite and declaration output

Configure Vite library mode and declaration output:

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

Update `external` to match runtime imports. If the package uses Vue single-file components, install and configure `@vitejs/plugin-vue`:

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

- Set `entryFileNames`, `chunkFileNames`, and `assetFileNames` to the required output paths. Use `[extname]` for assets with different extensions.
- For conditional chunk names, use `chunkInfo`. See [Rollup chunk naming](https://rollupjs.org/configuration-options/#output-chunkfilenames) and [asset naming](https://rollupjs.org/configuration-options/#output-assetfilenames).

If declaration bundling conflicts, set `bundleTypes: false`. Export public types from `src/index.ts`:

```typescript
export type * from './types';
```

or explicitly:

```typescript
export type {
  FlowerOptions,
  FlowerResult,
} from './types';
```

Write exported types in `.ts` files, not `.d.ts` files. Verify generated declarations contain all public types.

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

Include Vue files and the Vue plugin only when needed. Add package-specific aliases and types. If TypeScript checks `vite.config.ts` separately, add `tsconfig.node.json`:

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

Run `yarn dev` from `assets/`; output goes to `assets/dist/`.

## 3. Bundle dependencies

Externalize shared or large runtime dependencies in `rollupOptions.external`. Common packages:

- `@windwalker-io/unicorn-next`
- `@lyrasoft/ts-toolkit`
- `bootstrap`
- `vue`, when the consuming application provides Vue

- Declare every externalized runtime dependency in `dependencies`.
- Match external identifiers to imported package paths, including subpaths.

Bundle small, package-private utilities when appropriate, such as individual `lodash-es` functions, `dush`, and `fs-extra`.

If local development bundles duplicate dependencies, add only the affected packages to the host Vite config's `resolve.dedupe`:

```typescript
resolve: {
  dedupe: ['vue', 'bootstrap', '@windwalker-io/unicorn-next'],
}
```

Use `dedupe` only as a development workaround; correct dependency declarations or version conflicts in the package.

## 4. Export package entry points

Export public functions from `src/index.ts`. Use dynamic imports for independently loaded features:

```typescript
export function useFlower(): Promise<typeof import('./flower')> {
  return import('./flower');
}

export async function useFlowerEditor() {
  const { createFlowerEditor } = await import('./flower-editor');

  return createFlowerEditor();
}
```

In the consuming application's TypeScript entry point, import and call the function:

```typescript
import { useFlower } from '@lyrasoft/flower';

useFlower();
```

- Pass required selectors and options through the exported function.
- Do not rely on implicit browser-script loading; use the host application's bundler.

Do not leave required initialization as an unreferenced top-level side effect. Put it in a function and export the initialization promise or another reachable symbol:

```typescript
async function init() {
  customElement.define(Foo.name, Foo);

  return useUniDirective('foo', {
    mounted(el) {
      module(el, 'foo', () => new Foo());
    },
  });
}

export const ready = init();
```

Import the relevant export in the consuming application.

## 5. Configure package metadata

Match metadata paths to generated files. For `src/index.ts` emitting `dist/index.js`, set:

```json
{
  "name": "@lyrasoft/flower",
  "type": "module",
  "main": "dist/index.js",
  "module": "dist/index.js",
  "types": "dist/index.d.ts"
}
```

Update paths for other entry filenames. For multiple public entry points, define an `exports` map and verify each JavaScript and declaration file exists in `dist/`.

## 6. Register assets with Windwalker

For Windwalker 4.2 and later, register the assets as a vendor in the package's `composer.json`:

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

Merge the vendor entry into existing `extra.windwalker.assets`; retain other package and module entries.

Run asset synchronization or Composer installation, then install host JavaScript dependencies:

```shell
./windwalker asset:sync
# or
composer install
yarn
```

Import the package by its npm name from the host application:

```typescript
import { useFlower } from '@lyrasoft/flower';

useFlower();
```

- Run `yarn dev` or `yarn watch` in package `assets/`.
- Run the host application's dev server separately.

If the host must expose package CSS or fonts to the browser, add the vendor name to `installVendors()`.

### Legacy asset-link approach

For older Windwalker setups, configure:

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

After asset installation, import from TypeScript using `~vendor`, or load the built module dynamically:

```typescript
import { useFlower } from '~vendor/lyrasoft/flower/dist';

useFlower();
```

```typescript
import('@vendor/lyrasoft/flower/dist/index.js');
```

Use vendor registration for new packages.

## 7. Vue entry points

Put Vue app creation and mounting behind an exported function:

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

Load the Vue feature lazily from `src/index.ts`:

```typescript
export async function useFlowerVue(
  selector: string | Element,
  props?: Record<string, unknown>,
) {
  const { init } = await import('./flower-vue');

  return init(selector, props);
}
```

Import and initialize it in the host application:

```typescript
import { useFlowerVue } from '@lyrasoft/flower';

useFlowerVue('#flower-app');
```

## 8. Source imports and overrides

For local development before vendor registration, import the built `assets/dist/` entry by relative path. Replace it with the package name import after registration.

When importing package `src/` directly:

- Avoid package-only aliases (`~`, `~flower`) unless configured in the host with an absolute source path.
- Keep package and host TypeScript settings compatible, including `.ts` import extensions.
- Add `resolve.dedupe` only for confirmed duplicate dependencies.

For a full source override, install source files into the host project and rebuild them there. In `Package::install()`:

```php
$installer->installFiles(
    static::path('assets/src/**/*'),
    'resources/assets/src/flower',
    'assets'
);
```

For targeted customization, expose extension points such as replaceable Vue components. Do not instruct consumers to edit generated bundles.

## 9. CSS and SCSS

For one stylesheet that always accompanies a feature, import it inline and inject it during initialization:

```typescript
import css from '../../scss/field/file-drag.scss?inline';
import { injectCssToDocument } from '@windwalker-io/unicorn-next';

async function init() {
  injectCssToDocument(css);
  // Initialize the feature.
}

export const ready = init();
```

For independently loaded stylesheets, build separate CSS assets and load them from the host application. See the [Unicorn asset Vite configuration](https://github.com/windwalker-io/unicorn/blob/main/assets/vite.assets.config.ts).

## Verification checklist

- [ ] `yarn build` and `yarn build:prod` succeed from the package's `assets/` directory.
- [ ] The output files in `assets/dist/` match `main`, `module`, `types`, and any `exports` entries.
- [ ] Public types are exported from `src/index.ts` and present in the generated declarations.
- [ ] External runtime dependencies are declared in `dependencies` and installed by the host application.
- [ ] The host app imports a public package entry and explicitly calls the required initializer.
- [ ] Vue plugin, aliases, CSS outputs, and dedupe settings are included only when the package actually needs them.
