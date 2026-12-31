# Dependencies

State after rework step 3. OpenCloud packages are **devDependencies**, matching OpenCloud's
extensions: the host provides those shared modules at runtime. The one **runtime dependency** is
the ZIP library, which is bundled into the app.

## dependencies (bundled)

| Package          | Range                                  | Role                                                                                                                                                                                                                                                                                                             |
| ---------------- | -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@zip.js/zip.js` | `2.24.0` (exact, like `web-app-unzip`) | ZIP reading and writing. Imported **only** from `@zip.js/zip.js/lib/zip-native.js`: the default build uses WebAssembly (`zip-module.wasm`), which OpenCloud's production CSP blocks; the native build uses the browser's `DecompressionStream` in an inline `blob:` worker. Do not import from the package root. |

TAR and gzip need no library (own parser + browser `DecompressionStream`). XZ/LZMA uses our own
decoder (`src/engine/xz.ts`, `lzma/`, partly adapted from xz-compat, MIT). bzip2 uses
**vendored code**, not an npm package: `src/engine/bzip2.ts` is a port of `seek-bzip` 2.0.0 (MIT),
whose npm build depends on Node's `Buffer` and can't run in a browser. License texts:
`THIRD-PARTY-NOTICES.md`.

## devDependencies (installed versions from `pnpm-lock.yaml`)

| Package                          | Range   | Installed | Role                                                                                           |
| -------------------------------- | ------- | --------- | ---------------------------------------------------------------------------------------------- |
| `@opencloud-eu/web-pkg`          | ~8.2.2  | 8.2.2     | `defineWebApplication`, `AppWrapperRoute`, `formatFileSize`, types (host-provided at runtime)  |
| `@opencloud-eu/web-client`       | ~8.2.2  | 8.2.2     | `Resource` type, WebDAV client (host-provided)                                                 |
| `@opencloud-eu/extension-sdk`    | ~8.2.2  | 8.2.2     | `defineConfig` for Vite/Vitest                                                                 |
| `@opencloud-eu/tsconfig`         | ~8.2.2  | 8.2.2     | Base `tsconfig`                                                                                |
| `@opencloud-eu/eslint-config`    | ~8.2.2  | 8.2.2     | ESLint rules                                                                                   |
| `@opencloud-eu/prettier-config`  | ~8.2.2  | 8.2.2     | Prettier rules                                                                                 |
| `@opencloud-eu/web-test-helpers` | ~8.2.2  | 8.2.2     | `mount`, `defaultPlugins` for tests                                                            |
| `vue`                            | ^3.5.10 | 3.5.44    | Host-provided at runtime                                                                       |
| `vue3-gettext`                   | 4.0.1   | 4.0.1     | `useGettext` (host-provided)                                                                   |
| `vite`                           | ^8.0.3  | 8.3.8     | Build                                                                                          |
| `vitest`                         | ^5.0.0  | 5.0.5     | Tests                                                                                          |
| `happy-dom`                      | ^21.0.4 | 21.0.4    | Test DOM                                                                                       |
| `@vue/test-utils`                | ^2.4.6  | 2.5.1     | Component mounting                                                                             |
| `vitest-mock-extended`           | ^5.0.0  | 5.1.1     | `mock<T>()`                                                                                    |
| `@playwright/test`               | 1.64.1  | 1.64.1    | E2E tests in Chromium 156 ([e2e](../testing/e2e.md)); exact pin, its Chromium is bundled to it |
| `typescript`                     | ^6.0.3  | 6.0.3     | Type-check                                                                                     |
| `vue-tsc`                        | ^3.2.6  | 3.3.13    | `.vue` type-check                                                                              |
| `eslint`                         | ^10.1.0 | 10.13.0   | Lint                                                                                           |
| `prettier`                       | ^3.8.1  | 3.9.10    | Format                                                                                         |
| `tailwindcss`                    | ^4.0.0  | 4.3.3     | Utility CSS (SDK runs `@tailwindcss/vite`)                                                     |
| `@types/node`                    | ^24.0.0 | 24.19.2   | Node types for config files                                                                    |

## Server helper (`server/go.mod`)

| Module                          | Version | Role                                                                                                                                                                                                                                                           |
| ------------------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Go                              | 1.27    | Toolchain (`golang:1.27-alpine` in the Dockerfile; `~/.local/go` on the dev machine); built with 1.27.5 since helper 0.5.3                                                                                                                                     |
| `github.com/ulikunitz/xz`       | v0.5.17 | Raw LZMA/LZMA2 (`lzma.Reader2`) for xz, legacy `.lzma`, ZIP and 7z; BSD-3-Clause ([notices](../../THIRD-PARTY-NOTICES.md)). Its own xz reader is **not** used (no dictionary limit, no BCJ filters)                                                            |
| `github.com/bodgit/sevenzip`    | v1.6.5  | 7z (0.4.0); BSD-3-Clause. Used through a **patched copy** in `server/third_party/sevenzip` (`replace` in `go.mod`) that caps header counts and size ([zip-and-7z](../source/archive-helper/zip-and-7z.md)); its LZMA/LZMA2/PPMd/zstd/AES decoders are replaced |
| `github.com/klauspost/compress` | v1.20.2 | zstd for ZIP (method 93) and 7z, window capped at 256 MiB; BSD-3-Clause                                                                                                                                                                                        |
| `github.com/stangelandcl/ppmd`  | v0.1.1  | PPMd for 7z, memory checked first; MIT                                                                                                                                                                                                                         |

Indirect (through sevenzip): brotli, lz4 (v4.1.35 since helper 0.5.3; v4.1.27 was retracted), bodgit/plumbing, bodgit/windows, golang-lru (MPL-2.0),
afero, go4.org, golang.org/x/text (v0.43.0 since helper 0.5.1, GO-2026-6629); licenses in [notices](../../THIRD-PARTY-NOTICES.md). Deflate64
is our own port of Go's `compress/flate` (`server/internal/deflate64`). gzip, bzip2, deflate, tar,
CRC/SHA and HTTP come from Go's standard library; `archive/zip` only writes test files. The
runtime image is `gcr.io/distroless/static-debian12` (no shell, no package manager).

## OpenCloud version alignment

The main server runs OpenCloud rolling **9.1.0** (since 0.6.0; 0.5.x and older targeted 8.0.1).
OpenCloud's server version and its web UI version are numbered separately: each server release
bundles one web UI release, set by `WEB_ASSETS_VERSION` in `services/web/Makefile` of
`opencloud-eu/opencloud`. 9.1.0 bundles web **v8.2.2** (8.0.1 bundled v8.0.0), so the
`@opencloud-eu/*` packages are pinned to `~8.2.2`. There are no 9.x web packages on npm.

Rule: pin the packages to the web UI version bundled with the **oldest OpenCloud version the app
is deployed to**, and bump the pins when the server is upgraded. 8.2.2 keeps the SDK's Vite/Vitest
ranges and `@module-federation/vite` 1.14.2; all checks pass without code changes.

## Security overrides (`pnpm-workspace.yaml`, since 0.5.1)

The `@opencloud-eu/*` pins bring in some old sub-dependencies that Dependabot flags. The overrides
only change our own install (build and tests), and none of these packages end up in `dist/`. At
runtime the host-provided packages (`web-client`, with `webdav` and `fast-xml-parser`) come from
OpenCloud's own web bundle, which these overrides can't change; fixes there ship with OpenCloud.
Because the pins stay on one web UI line (`~8.2.2`), the fixed versions are forced with pnpm
`overrides` in `pnpm-workspace.yaml`:

| Package                         | Pulled in by                                              | Forced to |
| ------------------------------- | --------------------------------------------------------- | --------- |
| `@module-federation/dts-plugin` | `@module-federation/vite` 1.14.2 (extension-sdk)          | ^2.9.7    |
| `axios`                         | `web-client`                                              | ^1.22.0   |
| `ws`                            | `@module-federation/dts-plugin`, `isomorphic-ws`          | ^8.23.4   |
| `follow-redirects`              | `axios`                                                   | ^1.16.2   |
| `minimatch`                     | `webdav` (web-client, 9.x), ESLint, `editorconfig` (10.x) | ^11.0.25  |
| `fast-xml-parser`               | `web-client` 8.2.2, `webdav` (5.11.x)                     | ^5.12.0   |
| `glob`                          | `js-beautify` (`@vue/test-utils`), `vue3-gettext`         | ^15.0.14  |

The dts-plugin isn't run (the SDK sets `dts: false`). minimatch 11 keeps the `minimatch` export
and the `matchBase` option that webdav uses. `fast-xml-parser` and `glob` were added in 0.6.0 for
the 8.2.2 packages; glob 15 keeps the API `vue3-gettext` and `js-beautify` use (unit tests and
`pnpm l10n:extract` pass).

`dts-plugin` 2.3.1 is replaced as a whole (0.6.1) because its `node-schedule` loads
`cron-parser/lib/date`, which the fixed `cron-parser` 5 no longer has, so `node-schedule`
can't load with it. dts-plugin 2.8.0+ dropped `node-schedule`, and 2.9.7 also needs no
`adm-zip` override. `vite` stays on 8.3.x in the lockfile (8.3.8 has the fix) because 8.4 changes
the bundler (rolldown 1.6) and most of the built files.

`pnpm audit` reports nothing as of 2026-12-30. Remove an override once its parent package ships the fix, for
example when the pins move to a newer OpenCloud line.

## Known install warnings (harmless, upstream)

`pnpm peers check` reports three unmet peers inside OpenCloud's own dependency tree:

- `focus-trap-vue` wants `focus-trap ^7` (8 installed via web-pkg).
- `@tiptap/extension-table-of-contents` wants `@tiptap/core` and `@tiptap/pm` 3.34.0 (3.32.0 installed via
  web-pkg 8.2.2).

Also two deprecated sub-dependencies (`@tiptap/y-tiptap`, `node-domexception`). OpenCloud's own repo
has the same tree.

## Removed in step 1

`fflate`, `pako`, `node-7z`, `unrar-js`, `tar-stream` (legacy app / never used), the
`@opencloud/core` peer (doesn't exist), and all webpack/Babel tooling.

## Evaluated decoders (step 4, checked in the npm tarballs)

| Package                  | Verdict                                                                                                                                                                                       |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `seek-bzip` 2.0.0 (MIT)  | Pure JS, no WebAssembly, but uses Node `new Buffer()` → **ported** into `src/engine/bzip2.ts`                                                                                                 |
| `xz-decompress` 0.2.3    | Uses WebAssembly → rejected                                                                                                                                                                   |
| `xz-compat` 1.2.11 (MIT) | Node-only as published (`process`, `path`, native-module loader); its LZMA decoder structure was **adapted** in step 4b (`src/engine/lzma/`); the container (28-bit integer cap) was not used |
| `libarchive.js`          | WebAssembly → not usable without a CSP change ([roadmap-considerations](../overview/roadmap-considerations.md))                                                                               |

## When changing dependencies

Update this table (ranges and installed versions), the security overrides, [build-tooling](build-tooling.md) and
[project-status](../overview/project-status.md). Commit the updated `pnpm-lock.yaml`.
