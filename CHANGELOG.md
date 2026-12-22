## [Unreleased]

## [1.1.3](https://github.com/WYRE-AI/node-syncro/compare/v1.1.2...v1.1.3) (2026-12-17)


### Bug Fixes

* **deps:** bump vite to a patched version (CVE-2026-140097) ([#113](https://github.com/WYRE-AI/node-syncro/issues/113)) ([a32d77c](https://github.com/WYRE-AI/node-syncro/commit/a32d77c7c08ff6023fd45881b4c812c959e91171))


## [1.1.2](https://github.com/WYRE-AI/node-syncro/compare/v1.1.1...v1.1.2) (2026-10-13)


### Bug Fixes

* **dependabot:** ungroup msw/vitest majors from auto-merged dev-dependencies ([#92](https://github.com/WYRE-AI/node-syncro/issues/92)) ([b736cb2](https://github.com/WYRE-AI/node-syncro/commit/b736cb2642dfd2e11a29faf337bfb34c9895c369))


## [1.1.1](https://github.com/WYRE-AI/node-syncro/compare/v1.1.0...v1.1.1) (2026-09-15)


### Bug Fixes

* **deps:** bump vitest to resolve CVE-2026-84373 ([#83](https://github.com/WYRE-AI/node-syncro/issues/83)) ([341e29e](https://github.com/WYRE-AI/node-syncro/commit/341e29e5f377157b3cfabc120772e2f9c9409ac9))
* **deps:** resolve js-yaml CVE-2026-84375 ([#86](https://github.com/WYRE-AI/node-syncro/issues/86)) ([358442e](https://github.com/WYRE-AI/node-syncro/commit/358442e2e137534b9bba3094ac2f96a7fd46c242))


# [1.1.0](https://github.com/WYRE-AI/node-syncro/compare/v1.0.8...v1.1.0) (2026-09-04)


### Features

* **release:** use extracted CHANGELOG notes instead of --generate-notes ([#81](https://github.com/WYRE-AI/node-syncro/issues/81)) ([e79c7c6](https://github.com/WYRE-AI/node-syncro/commit/e79c7c6a5428d38187ad4ba150e4b70d021c5373)), closes [node-datto-rmm#77](https://github.com/node-datto-rmm/issues/77)


## [1.0.8](https://github.com/WYRE-AI/node-syncro/compare/v1.0.7...v1.0.8) (2026-09-04)


### Bug Fixes

* **security:** resolve dependabot alerts via npm audit fix ([#78](https://github.com/WYRE-AI/node-syncro/issues/78)) ([57152a2](https://github.com/WYRE-AI/node-syncro/commit/57152a2e94c32732845c87364222bf60cbfaebd2))


## [1.0.7](https://github.com/WYRE-AI/node-syncro/compare/v1.0.6...v1.0.7) (2026-08-25)


### Bug Fixes

* **deps:** ignore undici in dependabot -- nested unreachable copy in npm's bundled tree ([#74](https://github.com/WYRE-AI/node-syncro/issues/74)) ([c75d036](https://github.com/WYRE-AI/node-syncro/commit/c75d03694299ae545b9a371efc136ecb462da28f))
* migrate to WYRE-AI org (npm scope, ghcr namespace, registry) ([#76](https://github.com/WYRE-AI/node-syncro/issues/76)) ([0919728](https://github.com/WYRE-AI/node-syncro/commit/09197286b855cc36447606a7712167241632d188))

## [1.0.6](https://github.com/WYRE-AI/node-syncro/compare/v1.0.5...v1.0.6) (2026-08-06)


### Bug Fixes

* **deps:** ignore unreachable ip-address advisory in dependabot config ([#68](https://github.com/WYRE-AI/node-syncro/issues/68)) ([3847cb6](https://github.com/WYRE-AI/node-syncro/commit/3847cb6f2ef728c045e3d8052c424ae518f8303e))

## [1.0.5](https://github.com/WYRE-AI/node-syncro/compare/v1.0.4...v1.0.5) (2026-07-18)


### Bug Fixes

* read HTTP response bodies exactly once ([#57](https://github.com/WYRE-AI/node-syncro/issues/57)) ([ddd68ce](https://github.com/WYRE-AI/node-syncro/commit/ddd68cece1d7c7ae1d95f333626c0450579afbb4))

## [1.0.4](https://github.com/WYRE-AI/node-syncro/compare/v1.0.3...v1.0.4) (2026-07-18)


### Bug Fixes

* **tsconfig:** restore include/exclude globs ([#43](https://github.com/WYRE-AI/node-syncro/issues/43)) ([fdcac1e](https://github.com/WYRE-AI/node-syncro/commit/fdcac1e4bfdd7931d8185edd8d9d3f4103dcfbdf))

## [1.0.3](https://github.com/WYRE-AI/node-syncro/compare/v1.0.2...v1.0.3) (2026-06-08)


### Bug Fixes

* **security:** bump vitest + @vitest/coverage-v8 1.x -> 3.2.6 ([#27](https://github.com/WYRE-AI/node-syncro/issues/27)) ([11409f4](https://github.com/WYRE-AI/node-syncro/commit/11409f4b4c6298dcbfb0bc4743368695c272bc03))

## [1.0.2](https://github.com/WYRE-AI/node-syncro/compare/v1.0.1...v1.0.2) (2026-05-20)


### Bug Fixes

* packaging exports + remove API key from URLs ([#2](https://github.com/WYRE-AI/node-syncro/issues/2)) ([ec25bce](https://github.com/WYRE-AI/node-syncro/commit/ec25bce9594befa7a7b802ec0e218cccf237c49c))

## [1.0.1](https://github.com/WYRE-AI/node-syncro/compare/v1.0.0...v1.0.1) (2026-03-02)


### Bug Fixes

* require Node 22+ (semantic-release@25 compatibility) ([ab6e86a](https://github.com/WYRE-AI/node-syncro/commit/ab6e86a01135a25b09a23af0171044a0ea626e2f))
* require Node 22+ (semantic-release@25 compatibility) ([b025ff8](https://github.com/WYRE-AI/node-syncro/commit/b025ff8c41fb49fc6b37da29283dfedc51145049))

# 1.0.0 (2026-02-05)


### Bug Fixes

* Add ESLint configuration file ([820fa78](https://github.com/asachs01/node-syncro/commit/820fa78bd529e8a243b4b92e9853496f0a2d3da4))
* Add semantic-release plugins as devDependencies ([8224cf8](https://github.com/asachs01/node-syncro/commit/8224cf869ae5e07cdd153068e35fbb3018845e1a))


### Features

* Add semantic-release for GitHub Packages publishing ([2b828e8](https://github.com/asachs01/node-syncro/commit/2b828e850fd86a68a8f9ff688a56dc1f4eeec192))
* Initial release of node-syncro v0.1.0 ([5024b65](https://github.com/asachs01/node-syncro/commit/5024b65df786edb21fe3e3ff11a959ed013dec1b))

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Add `"type": "module"` to `package.json` so tsup emits `index.js` (ESM) and
  `index.cjs` (CJS), matching the `main`/`exports` map. Previously `require()`
  of the published package failed because the files did not exist.
- Make the 5xx server-error retry path consistent with the 429 path. It now
  uses the configurable `rateLimit.maxRetries` and exponential backoff instead
  of a single hardcoded retry with a fixed 1000ms delay.
- Remove unused `url` variable declarations from the test mock handlers that
  were failing `eslint`.

### Changed

- Standardize the Node.js baseline on Node 22: bump `@types/node` to `^22`,
  set the `tsup` build target to `node22`, and align the CI matrix to Node 22.
  Note: `eslint` remains at v8 (EOL) deliberately — a v10 upgrade requires a
  flat-config rewrite and is out of scope here.

### Security


- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).
- Run `npm audit fix` for non-breaking advisories, reducing reported
  vulnerabilities from 23 to 8. The remaining 8 (all devDependencies) require a
  major `vitest` v4 upgrade and were left in place to avoid breaking changes.

- Send the Syncro API key in the `Authorization` request header instead of an
  `api_key` URL query parameter, preventing the key from leaking into server
  and proxy access logs.

## [0.1.0] - 2026-02-04

### Added

- Initial release of node-syncro
- Full TypeScript support with complete type definitions
- SyncroClient with configuration options
  - API key authentication via query parameter
  - Subdomain or explicit base URL configuration
  - Configurable rate limiting
- Complete endpoint coverage:
  - Customers: list, get, create, update, delete
  - Contacts: list, get, create, update, delete
  - Tickets: list, get, create, update, delete, addComment, timer operations
  - Assets: list, get, create, update, delete
  - Invoices: list, get, create, update, delete, email, print, markSent
  - Estimates: list, get, create, update, delete, email, convertToInvoice
  - Line Items: list, get, create, update, delete
  - Contracts: list, get, create, update, delete
  - Appointments: list, get, create, update, delete
  - Products: list, get, create, update, delete
  - Payments: list, get, create, update, delete
  - Ticket Timers: list, get, create, update, delete
  - RMM Alerts: list, get, mute, resolve
  - Leads: list, get, create, update, delete, convert
  - Canned Responses: list, get
  - Ticket Problem Types: list, get
  - Wiki Pages: list, get, create, update, delete
  - Settings: get
  - Me: get current user
- Automatic pagination with async iterators and `listAll()` methods
- Built-in rate limiting (180 req/min)
  - Request tracking in rolling window
  - Preemptive throttling at configurable threshold
  - Automatic retry with exponential backoff on 429
- Custom error classes:
  - SyncroError (base)
  - SyncroAuthenticationError (401, 403)
  - SyncroNotFoundError (404)
  - SyncroValidationError (422)
  - SyncroRateLimitError (429)
  - SyncroServerError (500+)
- Comprehensive test suite with MSW mocks
- ESM and CommonJS builds
- Full documentation with examples

[Unreleased]: https://github.com/asachs01/node-syncro/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/asachs01/node-syncro/releases/tag/v0.1.0
