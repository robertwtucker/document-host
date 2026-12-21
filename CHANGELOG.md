# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `cosign`, `verify`, and `release` Makefile targets that sign and verify the container image by its multi-arch manifest digest rather than its tag; the signing password is decrypted on demand and scoped to the `cosign` subprocess.

### Changed

- Dependabot now groups coupled packages so they are always bumped together: `react`/`react-dom` (and their types), `next`/`eslint-config-next`, and `@typescript-eslint/*`. It also checks GitHub Actions monthly ([#312](https://github.com/robertwtucker/document-host/pull/312), [#321](https://github.com/robertwtucker/document-host/pull/321)).
- `@types/node` moved from 25.x back to 24.x to match the Node 24 runtime, and Dependabot now ignores its major updates ([#321](https://github.com/robertwtucker/document-host/pull/321)).
- Bumped `next` and `eslint-config-next` to 16.4.5 ([#303](https://github.com/robertwtucker/document-host/pull/303), [#315](https://github.com/robertwtucker/document-host/pull/315), [#329](https://github.com/robertwtucker/document-host/pull/329)).
- Bumped `react`/`react-dom` to 19.3.1 and `@types/react` to 19.3.3 ([#310](https://github.com/robertwtucker/document-host/pull/310), [#330](https://github.com/robertwtucker/document-host/pull/330)).
- Bumped `next-auth` to 5.0.0-beta.32 ([#303](https://github.com/robertwtucker/document-host/pull/303)).
- Bumped `vitest` to v5.0.3 ([#319](https://github.com/robertwtucker/document-host/pull/319)).
- Bumped `@typescript-eslint/*` to 8.72.1 ([#326](https://github.com/robertwtucker/document-host/pull/326)).
- Bumped `postcss` to 8.5.32 ([#302](https://github.com/robertwtucker/document-host/pull/302), [#320](https://github.com/robertwtucker/document-host/pull/320), [#327](https://github.com/robertwtucker/document-host/pull/327)).
- Bumped `@radix-ui/react-slot` to 1.3.3, `jose` to 6.2.4, `tailwind-merge` to 3.7.0, `prettier` to 3.9.9, and `prettier-plugin-tailwindcss` to 0.8.1 ([#304](https://github.com/robertwtucker/document-host/pull/304), [#308](https://github.com/robertwtucker/document-host/pull/308), [#318](https://github.com/robertwtucker/document-host/pull/318), [#306](https://github.com/robertwtucker/document-host/pull/306), [#305](https://github.com/robertwtucker/document-host/pull/305)).
- Updated CI actions: `actions/checkout` to v7, `actions/setup-node` to v7, and `pnpm/action-setup` to v6 ([#314](https://github.com/robertwtucker/document-host/pull/314), [#328](https://github.com/robertwtucker/document-host/pull/328), [#313](https://github.com/robertwtucker/document-host/pull/313)).
- Bumped `tailwindcss` and `@tailwindcss/postcss` to 4.3.5.
- `vite` is now an explicit dev dependency (^7.3.8) instead of an auto-installed peer of `vitest` and `@vitejs/plugin-react`, so Dependabot can update it.

### Security

- `next` 16.4.5 fixes several moderate advisories involving cross-tenant and cross-user cache disclosure and cache poisoning in `use cache` and Cache Components ([#329](https://github.com/robertwtucker/document-host/pull/329)).
- `mongodb` 7.9.0 fixes CVE-2026-126835, where OIDC bearer tokens could be sent to domains outside the application's allowlist ([#331](https://github.com/robertwtucker/document-host/pull/331)).
- Resolved all open Dependabot alerts in development tooling by moving transitive dependencies to patched versions: `vite` 7.3.8 (critical dev-server remote code execution, plus file-access and `launch-editor` issues), `cross-spawn` 7.1.2 (Windows command injection), `esbuild` 0.28.2, `js-yaml` 4.3.3, `postcss` 8.5.23+, `minimatch` 11.0.13, `brace-expansion` 1.1.22, `browserslist` 4.29.3, `@babel/core` 7.29.7, `@humanfs/node` 0.16.8, and `zod` 4.6.7.
- `semver` 6.3.2 and 7.8.6 fix a ReDoS in range parsing.

## [0.6.1] - 2026-06-14

### Changed

- Updated the container runtime base image from `distroless/nodejs24-debian12` to `distroless/nodejs24-debian13`.

## [0.6.0] - 2026-06-14

### Added

- Documents list rendered on the home page for users with the `list:documents` permission; each entry links to the document content (opens in a new tab) and shows file size, upload date, and the persisted tinyurl `shortLink`.
- Per-entry delete button on each card for users with the `delete:documents` permission, backed by a new `DELETE /api/[version]/documents/[id]` endpoint and a server-action that revalidates the list.
- `shortLink` is now persisted in GridFS `file.metadata` on insert so it survives across requests rather than only existing on the insert response.
- `size` field on `HostedDocument` (populated from GridFS `file.length`).
- Unit tests for the new `DELETE` route, `remove()` lib function, and the `sessionHasPermission` helper.

### Changed

- Consolidated OAuth verification: both NextAuth session and Bearer-header paths now share one `authorize()` helper that verifies the access token against the Auth0 JWKS, enforces audience/issuer, and checks the requested permission. Closes a gap where session tokens were permission-checked via unverified JWT decode.
- JWKS resolver is now created lazily at module scope (was rebuilt per request).
- UI gating in server components (`app/page.tsx`, `app/documents/[id]/page.tsx`) now goes through verified `sessionHasPermission()` instead of unverified decode.
- `lib/jwt.ts` inlined into `lib/authorize.ts` so the entire auth surface lives in one file; only `authorize`, `sessionHasPermission`, and `verifyAccessToken` are exported.
- Documents in the list are now sorted newest-first.
- Bumped minor and patch versions across the board: `next` to 16.2.9, `react`/`react-dom` to 19.2.7, `mongodb` to 7.3.0, `tailwindcss` to 4.3.1, `vitest` to 4.1.8, `@typescript-eslint/*` to 8.61.0, and others.

### Removed

- Non-functional `SearchBar` component from the home page. Will revisit if real usage shows filtering is needed.

### Fixed

- `.gitignore` now covers `.env` (previously only `.env*.local`) so a stray `git add -A` can't commit local secrets.

## [0.5.10] - 2026-04-13

### Changed

- Bumped `mongodb` to v7.1.0 ([#289](https://github.com/robertwtucker/document-host/pull/289))
- Bumped `lucide-react` to v0.575.0 ([#288](https://github.com/robertwtucker/document-host/pull/288))
- Bumped `@types/node` to v25.3.3 ([#290](https://github.com/robertwtucker/document-host/pull/290))
- Applied security updates to `flatted` and `minimatch` ([#291](https://github.com/robertwtucker/document-host/pull/291), [#287](https://github.com/robertwtucker/document-host/pull/287))
- Grouped npm_and_yarn dependency bumps ([#292](https://github.com/robertwtucker/document-host/pull/292))
- Bumped version to 0.5.10 ([#293](https://github.com/robertwtucker/document-host/pull/293))

## [0.5.9] - 2025-02-25

### Added

- Added unit and integration tests ([#285](https://github.com/robertwtucker/document-host/pull/285))

### Changed

- Migrated Next.js to v16 and Tailwind CSS to v4 ([#284](https://github.com/robertwtucker/document-host/pull/284))
- Updated CI workflow actions to latest versions ([#283](https://github.com/robertwtucker/document-host/pull/283))
- Applied security updates to `next`, `ajv`, and `minimatch` ([#282](https://github.com/robertwtucker/document-host/pull/282))
- Bumped `tailwindcss` to v3.4.19 ([#281](https://github.com/robertwtucker/document-host/pull/281))
- Bumped `eslint-config-next` to v16.1.1 ([#280](https://github.com/robertwtucker/document-host/pull/280))
- Bumped `@types/node` to v25.0.3 ([#279](https://github.com/robertwtucker/document-host/pull/279))
- Bumped `lucide-react` to v0.562.0 ([#278](https://github.com/robertwtucker/document-host/pull/278))
- Applied security updates to `next`, `glob`, and `js-yaml` ([#277](https://github.com/robertwtucker/document-host/pull/277))

## [0.5.8] - 2025-12-03

### Changed

- Adjusted Dockerfile for packaging changes in Node v24 ([#274](https://github.com/robertwtucker/document-host/pull/274))
- Bumped `next-auth` to v5.0.0-beta.30 ([#272](https://github.com/robertwtucker/document-host/pull/272))
- Bumped `@types/node` to v24.6.1 ([#271](https://github.com/robertwtucker/document-host/pull/271))
- Bumped `typescript` to v5.9.3 ([#270](https://github.com/robertwtucker/document-host/pull/270))
- Bumped `@types/react-dom` to v19.1.11 ([#269](https://github.com/robertwtucker/document-host/pull/269))
- Bumped `@typescript-eslint/parser` to v8.45.0 ([#268](https://github.com/robertwtucker/document-host/pull/268))
- Bumped `eslint` to v9.36.0 ([#267](https://github.com/robertwtucker/document-host/pull/267))

## [0.5.7] - 2025-09-18

### Changed

- Bumped `eslint` to v9.34.0 ([#265](https://github.com/robertwtucker/document-host/pull/265))
- Bumped `@typescript-eslint/parser` to v8.41.0 ([#264](https://github.com/robertwtucker/document-host/pull/264))
- Bumped `@types/node` to v24.3.0 ([#263](https://github.com/robertwtucker/document-host/pull/263))
- Bumped `lucide-react` to v5.542.0 ([#262](https://github.com/robertwtucker/document-host/pull/262))
- Bumped `mongodb` to v6.19.0 ([#261](https://github.com/robertwtucker/document-host/pull/261))

## [0.5.6] - 2025-08-07

### Changed

- Bumped `next-auth` to v5.0.0-beta.29 ([#259](https://github.com/robertwtucker/document-host/pull/259))
- Bumped `eslint-config-next` to v15.4.5 ([#258](https://github.com/robertwtucker/document-host/pull/258))
- Bumped `eslint-plugin-tailwindcss` to v3.18.2 ([#257](https://github.com/robertwtucker/document-host/pull/257))
- Bumped `@typescript-eslint/plugin` to v8.38.0 ([#256](https://github.com/robertwtucker/document-host/pull/256))
- Bumped `@eslint/plugin-kit` to v0.3.4 ([#254](https://github.com/robertwtucker/document-host/pull/254))
- Bumped `@types/node` to v24.0.10 ([#253](https://github.com/robertwtucker/document-host/pull/253))
- Bumped `@typescript-eslint/parser` to v8.38.0 ([#255](https://github.com/robertwtucker/document-host/pull/255),
  [#251](https://github.com/robertwtucker/document-host/pull/251))
- Bumped `lucide-react` to v0.525.0 ([#250](https://github.com/robertwtucker/document-host/pull/250))
- Bumped `@types/react-dom` to v19.1.7 ([#249](https://github.com/robertwtucker/document-host/pull/249))
- Bumped `eslint` to v9.32.0 ([#248](https://github.com/robertwtucker/document-host/pull/248))
- Bumped `brace-expansion` to v1.1.12 ([#247](https://github.com/robertwtucker/document-host/pull/247))

## [0.5.5] - 2025-06-11

### Changed

- Bumped CI to use node v24 ([#245](https://github.com/robertwtucker/document-host/pull/245))
- Bumped `@typescript-eslint/parser` to v8.33.0 ([#244](https://github.com/robertwtucker/document-host/pull/244))
- Bumped `eslint-plugin-prettier` to v5.4.1 ([#243](https://github.com/robertwtucker/document-host/pull/243))
- Bumped `postcss` to v8.5.4 ([#242](https://github.com/robertwtucker/document-host/pull/242))
- Bumped `@types/node` to v22.15.29 ([#241](https://github.com/robertwtucker/document-host/pull/241))
- Bumped `next-auth` to v5.0.0-beta.28 ([#240](https://github.com/robertwtucker/document-host/pull/240))
- Bumped Dockerfile base image to node v24 ([#239](https://github.com/robertwtucker/document-host/pull/239))

## [0.5.4] - 2025-05-22

### Changed

- Bumped `mongodb` to v6.16.0 ([#236](https://github.com/robertwtucker/document-host/pull/236))
- Bumped `@@types/node` to v22.15.3 ([#234](https://github.com/robertwtucker/document-host/pull/234))
- Bumped `next-auth` to v5.0.0-beta.27 ([#233](https://github.com/robertwtucker/document-host/pull/233))
- Bumped `eslint` to v9.25.1 ([#232](https://github.com/robertwtucker/document-host/pull/232))

## [0.5.3] - 2025-04-18

### Changed

- Bumped `eslint-config-next` to v15.2.4 ([#230](https://github.com/robertwtucker/document-host/pull/230))
- Bumped `eslint-config-prettier` to v10.1.1 ([#228](https://github.com/robertwtucker/document-host/pull/228))
- Bumped `jose` to v6.0.10 ([#227](https://github.com/robertwtucker/document-host/pull/227))
- Bumped `postcss` to v8.5.3 ([#224](https://github.com/robertwtucker/document-host/pull/224))
- Bumped `tailwind-merge` to v3.0.2 ([#223](https://github.com/robertwtucker/document-host/pull/223))
- Bumped `eslint-plugin-prettier` to v5.2.5 ([#226](https://github.com/robertwtucker/document-host/pull/226),
  [#220](https://github.com/robertwtucker/document-host/pull/220))
- Bumped `eslint-plugin-tailwindcss` to v3.0.18 ([#219](https://github.com/robertwtucker/document-host/pull/219))

## [0.5.2] - 2025-01-01

### Changed

- Bumped `lucide-react` to v0.469.0 ([#212](https://github.com/robertwtucker/document-host/pull/212))
- Bumped `@types/node` to v22.10.3 ([#213](https://github.com/robertwtucker/document-host/pull/213))
- Bumped `eslint-config-next` to v15.1.3 ([#214](https://github.com/robertwtucker/document-host/pull/214))
- Bumped `@radix-ui/react-slot` to v1.1.1 ([#215](https://github.com/robertwtucker/document-host/pull/215))
- Bumped `mongodb` to v6.12.0 ([#216](https://github.com/robertwtucker/document-host/pull/216))

## [0.5.1] - 2024-12-13

### Added

- Support for multi-arch builds with Docker ([#210](https://github.com/robertwtucker/document-host/pull/210))

### Changed

- Updated Next to v15.1 and React 19 ([#211](https://github.com/robertwtucker/document-host/pull/211))

## [0.5.0] - 2024-12-04

### Added

- Created simple front-end with integrated authentication ([#206](https://github.com/robertwtucker/document-host/pull/206))

### Changed

- Migrated to Next 15 and React 19-rc ([#208](https://github.com/robertwtucker/document-host/pull/208))
- Refactored and documented services in lib package ([#207](https://github.com/robertwtucker/document-host/pull/207))

### Fixed

- Resolved issues flagged after eslint update ([#208](https://github.com/robertwtucker/document-host/pull/208))

## [0.4.4] - 2024-12-02

### Changed

- Decreased `dependabot` update frequency to monthly
- Bumped `@types/node` to v22.10.1 ([#204](https://github.com/robertwtucker/document-host/pull/204),
  [#197](https://github.com/robertwtucker/document-host/pull/197),
  [#186](https://github.com/robertwtucker/document-host/pull/186),
  [#178](https://github.com/robertwtucker/document-host/pull/178),
  [#148](https://github.com/robertwtucker/document-host/pull/148))
- Bumped `mongodb` to v6.11.0 ([#203](https://github.com/robertwtucker/document-host/pull/203),
  [#185](https://github.com/robertwtucker/document-host/pull/185))
- Bumped `typescript` to v5.7.2 ([#202](https://github.com/robertwtucker/document-host/pull/202),
  [#189](https://github.com/robertwtucker/document-host/pull/189),
  [#147](https://github.com/robertwtucker/document-host/pull/147))
- Bumped `next` to v14.2.18 ([#201](https://github.com/robertwtucker/document-host/pull/201),
  [#179](https://github.com/robertwtucker/document-host/pull/179),
  [#156](https://github.com/robertwtucker/document-host/pull/156))
- Bumped `winston` to v3.17.0 ([#200](https://github.com/robertwtucker/document-host/pull/200),
  [#188](https://github.com/robertwtucker/document-host/pull/188),
  [#155](https://github.com/robertwtucker/document-host/pull/155))
- Bumped `@ianvs/prettier-plugin-sort-imports` to v4.4.0 ([#199](https://github.com/robertwtucker/document-host/pull/199))
- Bumped `eslint-config-next` to v15.0.3 ([#198](https://github.com/robertwtucker/document-host/pull/198),
  [#187](https://github.com/robertwtucker/document-host/pull/187))
- Bumped `postcss` to v8.4.49 ([#196](https://github.com/robertwtucker/document-host/pull/196),
  [#164](https://github.com/robertwtucker/document-host/pull/164),
  [#143](https://github.com/robertwtucker/document-host/pull/143))
- Bumped `tailwindcss` to v3.4.15 ([#195](https://github.com/robertwtucker/document-host/pull/195),
  [#154](https://github.com/robertwtucker/document-host/pull/154),
  [#144](https://github.com/robertwtucker/document-host/pull/144))
- Bumped `@types/react-dom` to v18.3.1 ([#193](https://github.com/robertwtucker/document-host/pull/193))
- Bumped `prettier-plugin-tailwindcss` to v0.6.8 ([#190](https://github.com/robertwtucker/document-host/pull/190),
  [#152](https://github.com/robertwtucker/document-host/pull/152))
- Bumped `@types/react` to v18.3.12 ([#184](https://github.com/robertwtucker/document-host/pull/184),
  [#172](https://github.com/robertwtucker/document-host/pull/172))
- Bumped `jose` to v5.9.6 ([#177](https://github.com/robertwtucker/document-host/pull/177))
- Bumped `next-auth` to v5.0.0-beta.25 ([#176](https://github.com/robertwtucker/document-host/pull/176),
  [#151](https://github.com/robertwtucker/document-host/pull/151))
- Bumped `@typescript-eslint/eslint-plugin` to v7.18.0 ([#153](https://github.com/robertwtucker/document-host/pull/153))
- Bumped `@typescript-eslint/parser` to v7.18.0 ([#146](https://github.com/robertwtucker/document-host/pull/146))

## Fixed

- Bumped `cross-spawn` to v7.0.5 to address a security advisory ([#194](https://github.com/robertwtucker/document-host/pull/194))
- Bumped `micromatch` to v4.0.8 to address a security advisory ([#180](https://github.com/robertwtucker/document-host/pull/180))

## [0.4.3] - 2024-07-24

### Changed

- Bumped `jose` to v5.6.3 ([#141](https://github.com/robertwtucker/document-host/pull/97),
  [#122](https://github.com/robertwtucker/document-host/pull/122),
  [#115](https://github.com/robertwtucker/document-host/pull/115))
- Bumped `eslint-plugin-prettier` to v5.2.1 ([#140](https://github.com/robertwtucker/document-host/pull/140))
- Bumped `@types/node` to v20.14.11 ([#139](https://github.com/robertwtucker/document-host/pull/139),
  [#131](https://github.com/robertwtucker/document-host/pull/131),
  [#124](https://github.com/robertwtucker/document-host/pull/124),
  [#110](https://github.com/robertwtucker/document-host/pull/110),
  [#108](https://github.com/robertwtucker/document-host/pull/108))
- Bumped `prettier` to v3.3.3 ([#138](https://github.com/robertwtucker/document-host/pull/138),
  [#117](https://github.com/robertwtucker/document-host/pull/117))
- Bumped `eslint-config-next` to v14.2.5 ([#137](https://github.com/robertwtucker/document-host/pull/137),
  [#118](https://github.com/robertwtucker/document-host/pull/118))
- Bumped `@ianvs/prettier-plugin-sort-imports` to v4.3.1 ([#136](https://github.com/robertwtucker/document-host/pull/136),
  [#129](https://github.com/robertwtucker/document-host/pull/129))
- Bumped `winston` to v3.13.1 ([#135](https://github.com/robertwtucker/document-host/pull/135))
- Bumped `postcss` to v8.4.39 ([#134](https://github.com/robertwtucker/document-host/pull/134))
- Bumped `next` to v14.2.5 ([#133](https://github.com/robertwtucker/document-host/pull/133),
  [#119](https://github.com/robertwtucker/document-host/pull/119))
- Bumped `tailwindcss` to v3.4.5 ([#132](https://github.com/robertwtucker/document-host/pull/132),
  [#109](https://github.com/robertwtucker/document-host/pull/109))
- Bumped `@typescript-eslint/eslint-plugin` to v7.16.0 ([#130](https://github.com/robertwtucker/document-host/pull/130),
  [#113](https://github.com/robertwtucker/document-host/pull/113))
- Bumped `typescript` to v5.5.3 ([#127](https://github.com/robertwtucker/document-host/pull/127),
  [#121](https://github.com/robertwtucker/document-host/pull/121))
- Bumped `mongodb` to v6.8.0 ([#126](https://github.com/robertwtucker/document-host/pull/126),
  [#105](https://github.com/robertwtucker/document-host/pull/105))
- Bumped `prettier-plugin-tailwindcss` to v0.6.5 ([#123](https://github.com/robertwtucker/document-host/pull/123),
  [#114](https://github.com/robertwtucker/document-host/pull/114),
  [#107](https://github.com/robertwtucker/document-host/pull/107))
- Bumped `@typescript-eslint/parser` to v7.14.1 ([#120](https://github.com/robertwtucker/document-host/pull/120),
  [#116](https://github.com/robertwtucker/document-host/pull/116),
  [#111](https://github.com/robertwtucker/document-host/pull/111),
  [#106](https://github.com/robertwtucker/document-host/pull/106))
- Bumped `next-auth` to v5.0.0-beta.19 ([#104](https://github.com/robertwtucker/document-host/pull/104))
- Bumped `@types/react` to v18.3.3 ([#103](https://github.com/robertwtucker/document-host/pull/103))

## [0.4.2] - 2024-05-22

### Added

- `eslint` and `prettier` for style enforcement [(#91)](https://github.com/robertwtucker/document-host/pull/91)
- `next-auth` for additional user authentication [(#86)](https://github.com/robertwtucker/document-host/pull/86)
- Created project Changelog [(#85)](https://github.com/robertwtucker/document-host/pull/85)

### Changed

- Bumped `mongodb` to v6.6.2 ([#101](https://github.com/robertwtucker/document-host/pull/101),
  [#94](https://github.com/robertwtucker/document-host/pull/94),
  [#88](https://github.com/robertwtucker/document-host/pull/88))
- Bumped `@types/node` to v20.12.12 ([#100](https://github.com/robertwtucker/document-host/pull/100),
  [#92](https://github.com/robertwtucker/document-host/pull/92),
  [#87](https://github.com/robertwtucker/document-host/pull/87))
- Bumped `@typescript-eslint/parser` to v7.10.0 [(#99)](https://github.com/robertwtucker/document-host/pull/99)
- Bumped `@typescript-eslint/eslint-plugin` to v7.10.0 ([#98](https://github.com/robertwtucker/document-host/pull/98),
  [#93](https://github.com/robertwtucker/document-host/pull/93))
- Bumped `jose` to v5.3.0 [(#97)](https://github.com/robertwtucker/document-host/pull/97)
- Bumped `pnpm` to v9.1.2
- Bumped `@types/react` to v18.3.2 [(#96)](https://github.com/robertwtucker/document-host/pull/96)
- Bumped `next-auth` to v5.0.0-beta.18 [(#95)](https://github.com/robertwtucker/document-host/pull/95)
- Removed environment variables obviated by new mongodb defaults [(#90)](https://github.com/robertwtucker/document-host/pull/90)
- Reworked mongodb URI creation to allow for Atlas connections [(#86)](https://github.com/robertwtucker/document-host/pull/86)

## [0.4.1] - 2024-05-03

### Changed

- Updated Docker build to use a [distroless](https://github.com/GoogleContainerTools/distroless)
  image (Node.js v22) [(#84)](https://github.com/robertwtucker/document-host/pull/83)
- Switched to [pNpm](https://pnpm.io) for package managment [(#83)](https://github.com/robertwtucker/document-host/pull/82)
- Bumped `react-dom` to v18.3.1 [(#80)](https://github.com/robertwtucker/document-host/pull/80)
- Bumped `react` to v18.3.1[(#79)](https://github.com/robertwtucker/document-host/pull/79)
- Updated CI script to use Node.js [(#78)](https://github.com/robertwtucker/document-host/pull/78)

## [0.4.0] - 2024-04-27

### Changed

- \[**BREAKING**\] Authentication (OAuth v2) now required to create new documents
  [(#6)](https://github.com/robertwtucker/document-host/issues/6)
- Implemented v2 endpoints for API responses that were modified
- Re-wrote as a [Next.js](https://nextjs.org) application [(#45)](https://github.com/robertwtucker/document-host/pull/45)

## [0.3.21] - 2024-04-16

### Fixed

- `golangci-lint` now flagging unused parameters [(#76)](https://github.com/robertwtucker/document-host/pull/76)

### Changed

- Bumped `Go` to v1.22.2 [#77](https://github.com/robertwtucker/document-host/pull/77)
- Bumped `labstack/echo` to v4.12.0 [(#74)](https://github.com/robertwtucker/document-host/pull/74)
- Bumped `go.mongodb.org/mongo-driver` to v1.15.0 [(#73](https://github.com/robertwtucker/document-host/pull/73),
  [#70)](https://github.com/robertwtucker/document-host/pull/70)
- Bumped `stretchr/testify` to v1.9.0 [(#72)](https://github.com/robertwtucker/document-host/pull/72)
- Bumped `go-playground/validator` to v10.19.0 [(#71)](https://github.com/robertwtucker/document-host/pull/71)

## [0.3.20] - 2024-01-16

### Changed

- Bumped `labstack/echo` to 4.11.4 [(#67](https://github.com/robertwtucker/document-host/pull/67),
  [#62)](https://github.com/robertwtucker/document-host/pull/62)
- Bumped `golang.org/x/crypto` to 0.17.0 [(#66)](https://github.com/robertwtucker/document-host/pull/66)
- Bumped `spf13/viper` to v1.18.2 [(#65)](https://github.com/robertwtucker/document-host/pull/65)
- Bumped `go.mongodb.org/mongo-driver` to v1.13.1 [(#63](https://github.com/robertwtucker/document-host/pull/63),
  [#61)](https://github.com/robertwtucker/document-host/pull/61)

## [0.3.19] - 2023-11-07

### Changed

- Bumped `go-playground/validator` to v10.16.0 [(#60)](https://github.com/robertwtucker/document-host/pull/60)
- Bumped `spf13/cobra` to v1.8.0 [(#59)](https://github.com/robertwtucker/document-host/pull/59)
- Bumped `labstack/echo` to v4.11.2 [(#58)](https://github.com/robertwtucker/document-host/pull/58)

## [0.3.18] - 2023-10-11

### Changed

- Bumped `golang.org/x/net` to v0.17.0 [(#56)](https://github.com/robertwtucker/document-host/pull/56)
- Bumped `spf13/viper` to v1.17.0 [(#55)](https://github.com/robertwtucker/document-host/pull/55)
- Bumped `go-playground/validator` to v10.15.5 [(#54)](https://github.com/robertwtucker/document-host/pull/54)

## [0.3.17] - 2023-09-19

### Changed

- Bumped `go-playground/validator` to v10.15.4 [(#53](https://github.com/robertwtucker/document-host/pull/53),
  [#52](https://github.com/robertwtucker/document-host/pull/52),
  [#51)](https://github.com/robertwtucker/document-host/pull/51)
- Bumped `jarcoal/httpmock` to v1.3.1 [(#50)](https://github.com/robertwtucker/document-host/pull/50)

## [0.3.16] - 2023-08-21

### Changed

- Bumped `Go` to v1.21.0 [(#48)](https://github.com/robertwtucker/document-host/pull/48)

## [0.3.15] - 2023-08-09

### Changed

- Bumped `go-playground/validator` to v10.15.0 [(#47)](https://github.com/robertwtucker/document-host/pull/47)
- Bumped `go.mongodb.org/mongo-driver` to v1.12.1 [(#46)](https://github.com/robertwtucker/document-host/pull/46)

## [0.3.14] - 2023-07-21

### Changed

- Bumped bump `labstack/echo` to v4.11.1 [(#44)](https://github.com/robertwtucker/document-host/pull/44)

## [0.3.13] - 2023-07-16

### Fixed

- [TinyURL](https://tinyurl.com) no longer allows use of `tiny.one` domain on
  free plan [(#42)](https://github.com/robertwtucker/document-host/pull/42)

## [0.3.12] - 2023-07-15

### Fixed

- Linter flagging deprecations in `go.mongodb.org/mongo-driver` [(#39)](https://github.com/robertwtucker/document-host/issues/39)

### Changed

- Bumped `go.mongodb.org/mongo-driver` to v1.12.0 [(#37)](https://github.com/robertwtucker/document-host/issues/37)

## [0.3.11] - 2023-07-14

### Changed

- Bumped `Go` to v1.20.5
- Bumped `go.mongodb.org/mongo-driver` to v1.11.7

## [0.3.10] - 2023-06-06

### Changed

- Bumped `stretchr/testify` to v1.8.4
- Bumped `sirupsen/logrus` to v1.9.3
- Bumped `spf13/viper` to v1.16.0
- Bumped `go-playground/validator` to v10.14.1

## [0.3.9] - 2023-05-23

### Changed

- Bumped `stretchr/testify` to v1.8.3
- Bumped `sirupsen/logrus` to v1.9.2
- Bumped `go-playground/validator` to v10.14.0

## [0.3.8] - 2023-05-09

### Changed

- Bumped `go-playground/validator` to v10.13.0
- Bumped `go.mongodb.org/mongo-driver` to v1.11.6

## [0.3.7] - 2023-04-10

### Added

- Created `dependabot` configuration for dependency management

### Changed

- Bumped `Go` to v1.20.2
- Bumped `spf13/cobra` to v1.7.0
- Bumped `go.mongodb.org/mongo-driver` to v1.11.4

## [0.3.6] - 2023-03-31

### Added

- Container image signing and verification with `cosign` [(#21)](https://github.com/robertwtucker/document-host/pull/21)
- Added "best-practice" configuration to CI for linting [(#20)](https://github.com/robertwtucker/document-host/pull/20)

### Fixed

- Various source issues flagged by linter [(#23)](https://github.com/robertwtucker/document-host/pull/23)

## [0.3.5] - 2022-12-19

### Fixed

- CVE-2022-40083 [(#13)](https://github.com/robertwtucker/document-host/issues/13)
- CVE-2022-32149 [(#14)](https://github.com/robertwtucker/document-host/issues/14)
- CVE-2022-27191 [(#15)](https://github.com/robertwtucker/document-host/issues/15)
- CVE-2022-27664 [(#16)](https://github.com/robertwtucker/document-host/issues/16)
- CVE-2022-41717 [(#17)](https://github.com/robertwtucker/document-host/issues/17)
- CVE-2022-29526 [(#18)](https://github.com/robertwtucker/document-host/issues/18)

### Changed

- Bumped `Go` to v1.19 [(#19)](https://github.com/robertwtucker/document-host/pull/19)

## [0.3.4] - 2022-03-03

### Fixed

- Really removed additional drop statement [(#12)](https://github.com/robertwtucker/document-host/pull/12)

## [0.3.3] - 2022-03-02

### Fixed

- Resolved issue with collection drops [(#11)](https://github.com/robertwtucker/document-host/pull/11)

## [0.3.2] - 2022-02-21

### Changes

- Updated module dependencies [(#10)](https://github.com/robertwtucker/document-host/pull/10)

## [0.3.1] - 2022-02-03

### Added

- Expanded `healthcheck` endpoint to include DB check [(#9)](https://github.com/robertwtucker/document-host/pull/9)
- Added CI test scripts and `golangci-lint` [(#8)](https://github.com/robertwtucker/document-host/pull/8)

## [0.3.0] - 2022-02-02

### Added

- Added [`spf13/cobra`](https://cobra.dev) for command-line support [(#7)](https://github.com/robertwtucker/document-host/pull/7)

### Changed

- Migrated logging from zap to logrus [(#7)](https://github.com/robertwtucker/document-host/pull/7)

## [0.2.1] - 2022-01-29

### Added

- Automated version stamping for Docker builds [(#3)](https://github.com/robertwtucker/document-host/pull/3)
- Added `vectra/mockery` to support testing

### Fixed

- Removed code configuration warnings [(#4)](https://github.com/robertwtucker/document-host/pull/4)

## [0.2.0] - 2022-01-25

### Changed

- Re-wrote using [Go](https://go.dev)
- Moved repository to Github

## [0.1.2] - 2020-02-28

### Changed

- Bumped `express` to v4.17.1
- Bumped `mongodb` to v3.5.3
- Bumped `mongoose` to v5.9.2
- Bumped `mongoose-gridfs` to v1.2.30

## [0.1.1] - 2020-02-27

### Fixed

- Set an expanded buffer size for incoming payloads

### Changed

- Replaced `node-bitlyapi` with `bitly4api` v1.0.1

## [0.1.0] - 2017-09-03

- Initial release

[unreleased]: https://github.com/robertwtucker/document-host/compare/v0.5.9...HEAD
[Unreleased]: https://github.com/robertwtucker/document-host/compare/v0.6.1...HEAD
[0.6.1]: https://github.com/robertwtucker/document-host/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/robertwtucker/document-host/compare/v0.5.10...v0.6.0
[0.5.10]: https://github.com/robertwtucker/document-host/compare/v0.5.9...v0.5.10
[0.5.9]: https://github.com/robertwtucker/document-host/compare/v0.5.8...v0.5.9
[0.5.8]: https://github.com/robertwtucker/document-host/compare/v0.5.7...v0.5.8
[0.5.7]: https://github.com/robertwtucker/document-host/compare/v0.5.6...v0.5.7
[0.5.6]: https://github.com/robertwtucker/document-host/compare/v0.5.5...v0.5.6
[0.5.5]: https://github.com/robertwtucker/document-host/compare/v0.5.4...v0.5.5
[0.5.4]: https://github.com/robertwtucker/document-host/compare/v0.5.3...v0.5.4
[0.5.3]: https://github.com/robertwtucker/document-host/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/robertwtucker/document-host/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/robertwtucker/document-host/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/robertwtucker/document-host/compare/v0.4.4...v0.5.0
[0.4.4]: https://github.com/robertwtucker/document-host/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/robertwtucker/document-host/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/robertwtucker/document-host/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/robertwtucker/document-host/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/robertwtucker/document-host/compare/v0.3.21...v0.4.0
[0.3.21]: https://github.com/robertwtucker/document-host/compare/v0.3.20...v0.3.21
[0.3.20]: https://github.com/robertwtucker/document-host/compare/v0.3.19...v0.3.20
[0.3.19]: https://github.com/robertwtucker/document-host/compare/v0.3.18...v0.3.19
[0.3.18]: https://github.com/robertwtucker/document-host/compare/v0.3.17...v0.3.18
[0.3.17]: https://github.com/robertwtucker/document-host/compare/v0.3.16...v0.3.17
[0.3.16]: https://github.com/robertwtucker/document-host/compare/v0.3.15...v0.3.16
[0.3.15]: https://github.com/robertwtucker/document-host/compare/v0.3.14...v0.3.15
[0.3.14]: https://github.com/robertwtucker/document-host/compare/v0.3.13...v0.3.14
[0.3.13]: https://github.com/robertwtucker/document-host/compare/v0.3.12...v0.3.13
[0.3.12]: https://github.com/robertwtucker/document-host/compare/v0.3.11...v0.3.12
[0.3.11]: https://github.com/robertwtucker/document-host/compare/v0.3.10...v0.3.11
[0.3.10]: https://github.com/robertwtucker/document-host/compare/v0.3.9...v0.3.10
[0.3.9]: https://github.com/robertwtucker/document-host/compare/v0.3.8...v0.3.9
[0.3.8]: https://github.com/robertwtucker/document-host/compare/v0.3.7...v0.3.8
[0.3.7]: https://github.com/robertwtucker/document-host/compare/v0.3.6...v0.3.7
[0.3.6]: https://github.com/robertwtucker/document-host/compare/v0.3.5...v0.3.6
[0.3.5]: https://github.com/robertwtucker/document-host/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/robertwtucker/document-host/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/robertwtucker/document-host/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/robertwtucker/document-host/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/robertwtucker/document-host/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/robertwtucker/document-host/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/robertwtucker/document-host/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/robertwtucker/document-host/releases/tag/v0.2.0
[0.1.1]: https://bitbucket.org/robertwtucker/docuhost/src/140274f190ea5cf56b89ca41f3f80d43e8c95a76
[0.1.0]: https://bitbucket.org/robertwtucker/docuhost/src/5dfdf9db9b5eac7782dcf86d3a351deace181ad3
