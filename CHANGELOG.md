# Changelog

## [1.0.5](https://github.com/apify/xlsx-stream/compare/v1.0.4...v1.0.5) (2026-12-09)


### Bug Fixes

* **ci:** don't fail release workflow when release-please opens no PR ([#40](https://github.com/apify/xlsx-stream/issues/40)) ([19a2dc6](https://github.com/apify/xlsx-stream/commit/19a2dc620450c6e8a2ac0232ee74c96ccd596283))

## Changelog

1.0.4 / 2026-05-07
- Fix handling of backpressure in streams to prevent unlimited data buffering

1.0.3 / 2024-08-07
==================
- Add `tslib` to dependencies

1.0.2 / 2024-05-18
==================
- Add `@types/node` to devDependencies to fix `.d.ts` files build

1.0.1 / 2024-05-13
==================
- Remove lodash dependency
- Update GitHub actions to use Node.js (16, 18, 20)
- Add typings and build with typescript compiler

1.0.0 / 2021-07-13
==================
- **BREAKING:** New API consistent with Node's Transform stream API. See README.md for new API usage.
- Updated packages: archiver, mocha
- Added new unit tests

0.0.x / 2019-09-26
==================
- Initial version with non-standard Stream API.
