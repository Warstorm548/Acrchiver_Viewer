# Project Status

Where the Archive Viewer stands. Merged to `main` (PR #1), rework **all 6 steps done**
(rebuilt setup; verified in a local copy of the production stack; real viewer in pure JavaScript;
bzip2, XZ/LZMA and single compressed files; large ZIPs by HTTP Range; translations, README, release zip). Version 0.2.2 (OpenCloud version check, runs only on 8.0.1; memory fixes from PR #3; Chromium e2e suite) is ready to release;
no tag or GitHub release yet. **0.3.0** (merged to `main` via PR #4, untagged) adds the optional
server helper for archives too large for the browser
([archive-helper overview](../source/archive-helper/overview.md)); **0.4.0** (merged via PR #5,
the first tagged release) lets it open 7z and large ZIPs ([zip-and-7z](../source/archive-helper/zip-and-7z.md));
**0.5.0** (released 2026-10-29, PR #6) gives the
helper its own version (0.5.0) with a viewer-side version gate (`src/helper/gate.ts`), a
required `ARCHIVE_HELPER_PORT` used by the helper and the proxy alike, separate changelogs and
release workflows, and the zip name `ArchiveViewer-<version>.zip`. **0.5.1** (released
2026-11-01, PR #7) fixes the Dependabot alerts in devDependencies
([dependencies](../tech-stack/dependencies.md#security-overrides-pnpm-workspaceyaml-since-051)).
**0.6.0** (released 2026-11-15, PR #9; helper **0.5.2** fixes three Go vulnerabilities) moves to OpenCloud **9.1.0** only (8.0.1
dropped) and builds against web 8.2.2, the web UI bundled with 9.1.0. **0.6.1** and helper **0.5.3**
(released 2026-12-30) fix the Dependabot / `pnpm audit` findings in devDependencies and move the
helper to Go 1.27.5.

## Summary

A standalone **OpenCloud web extension** (web UI v8) built with OpenCloud's own toolchain
(`@opencloud-eu/extension-sdk`, Vite 8, Vue 3, TypeScript 6, pnpm 11, Node 24), pinned to web
**8.2.2** because the main server runs rolling OpenCloud **9.1.0** (which bundles it). It opens **ZIP, TAR,
TAR.GZ/TGZ, TAR.BZ2/TBZ2, TAR.XZ/TXZ, TAR.LZMA/TLZ** archives and single **.gz / .bz2 / .xz / .lzma** files in the browser: browse folders, search, sort, preview text and images,
download single files or a selection as one zip. ZIPs of any size are read by HTTP Range requests
(tested with 3 GiB), so only the index and the opened files are fetched. Everything runs in **plain JavaScript (no
WebAssembly)**, so it works under OpenCloud's default production CSP with no server changes. The
optional Go **archive helper** (0.3.0) opens larger TAR-family and single compressed archives on
the server, within storage and download caps set by the admin; since 0.4.0 also 7z, large ZIPs
and ZIP entries the browser can't decompress (Deflate64, bzip2, LZMA, zstd, xz).
History: the original upload held a legacy vanilla-JS app, a broken webpack build and an nginx
deployment (removed in step 1); the old pre-v8 viewer was ported and deleted in step 3.

## Build / run status

| Item                              | Status                                                                                        |
| --------------------------------- | --------------------------------------------------------------------------------------------- |
| `pnpm install`                    | OK (lockfile committed; 3 harmless upstream peer warnings)                                    |
| `pnpm build`                      | OK → `dist/manifest.json`, `dist/js/*.mjs`, `dist/assets/*.css`; no `.wasm`, no `WebAssembly` |
| `pnpm check:types`                | OK                                                                                            |
| `pnpm lint` / `format:check`      | OK                                                                                            |
| `pnpm test:unit --run`            | OK, 292/292                                                                                   |
| `go test -race ./...` (`server/`) | OK (7 packages)                                                                               |
| Loaded in a running OpenCloud     | OK — local opencloud-compose, rolling 9.1.0 (0.6.0; 81/81 e2e), earlier 8.0.1                 |

## Feature status

| Feature                                                                | State                                                                                     |
| ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Registered for zip, tar, tar.gz/bz2/xz, tgz, gz, bz2, xz, 7z, rar      | Done                                                                                      |
| Read ZIP, TAR, TAR.GZ, TGZ                                             | Done (step 3)                                                                             |
| Folders, breadcrumb, whole-archive search, sort                        | Done (step 3)                                                                             |
| Preview text (first 1 MiB) and images (≤ 10 MiB)                       | Done (step 3)                                                                             |
| Download a file / a selection as one zip                               | Done (step 3)                                                                             |
| Size limits from `apps.yaml` (archive, uncompressed, entry; mobile)    | Done (step 5: 1 GiB / 2 GiB / 1 GiB desktop; mobile 128 / 384 / 256 MiB)                  |
| Memory fixes from browser testing (buffers, errors, CSP fallback)      | Done ([bugs](../known-issues/bugs.md) M-1–M-6)                                            |
| TAR.BZ2/TBZ2, single .gz/.bz2 (bzip2 in a Web Worker)                  | Done (step 4)                                                                             |
| TAR.XZ/TXZ, TAR.LZMA/TLZ, single .xz/.lzma (own decoder in the worker) | Done (step 4b)                                                                            |
| Large ZIPs via Range requests, signed-URL renewal, public links        | Done (step 5)                                                                             |
| German, Spanish, French UI (AI-drafted) + gettext tooling              | Done (step 6)                                                                             |
| Release zip (`pnpm package`)                                           | Done (step 6)                                                                             |
| Server helper for archives too large for the browser (caps, tickets)   | 0.3.0 ([archive-helper](../source/archive-helper/overview.md))                            |
| 7z, large ZIPs and extra ZIP codecs through the helper                 | 0.4.0 ([zip-and-7z](../source/archive-helper/zip-and-7z.md))                              |
| Helper version gate, readiness, one required port setting              | 0.5.0 ([overview](../source/archive-helper/overview.md), [ports](../deployment/ports.md)) |
| RAR, extract to folder, compress on the server                         | Roadmap only ([roadmap-considerations](roadmap-considerations.md))                        |

`README.md` was rewritten in step 6 to describe only what the app does.

## Rework plan

1. ~~Clean up and rebuild the setup~~ (done).
2. ~~Run OpenCloud locally (opencloud-compose, 8.0.1), install the app, confirm "Open with"~~ (done).
3. ~~Real viewer: pure-JS engine (ZIP/TAR/TAR.GZ), browser, preview, downloads, limits~~ (done).
4. ~~bzip2 (TAR.BZ2/TBZ2/BZ2) and single compressed files, pure JS in a worker~~ (done).
   4b. ~~XZ / TAR.XZ and legacy LZMA, own pure-JS decoder~~ (done).
5. ~~Large ZIPs via the `url` prop + Range reads; device-aware limits~~ (done).
6. ~~Translations (de/es/fr, AI-drafted), README rewrite, release zip, final docs pass~~ (done).

Decisions so far: approach A (pure JS, no CSP change), view + download (no writing to OpenCloud),
range reads for every ZIP, 1 GiB desktop / 128 MiB mobile limits, TAR header hopping deferred.
0.3.0: optional server helper (Go, own UID 1500:1500, temp copy of the compressed archive,
50 GB total / 25 GB per user, 10 GB downloads, confirmation above 1 GB, 3 downloads per user, no
admin bypass); compression and extract-to-folder decided but not built. 0.4.0: 7z and large ZIPs
through the same helper pattern; ZIPs over `maxArchiveSize` or with entries only the helper
decodes go to it; encrypted data refused; 7z library patched against header allocation bombs.
Details:
[opencloud-v8-compatibility](../architecture/opencloud-v8-compatibility.md).

## Metadata

- License **AGPL-3.0** (`LICENSE` = canonical gnu.org text; `package.json`; README; generated
  `dist/manifest.json`).
- Author **Warstorm548**; repo/bugs → `Warstorm548/Acrchiver_Viewer` (the GitHub name keeps its
  old spelling; the project and the local folder are `Archive_Viewer`). README states the project is
  independent and not affiliated with OpenCloud GmbH.
- Viewer version `0.6.1` (latest release `v0.6.1`), helper version `0.5.3` (own version, latest
  release `helper-v0.5.3`). `0.4.0` was the first tagged release (`v0.4.0`, published by the release workflow with
  the helper image `ghcr.io/warstorm548/archive-helper`; 0.2.2 and 0.3.0 were never released on
  their own; the old "1.0.0 Production Ready" changelog in
  `docs/original-docs/` is historical and inaccurate).
