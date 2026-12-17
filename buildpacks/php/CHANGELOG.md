# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.9.0] - 2026-12-17

### Added

- Added PHP 8.2.37. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Added PHP 8.3.38. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Added PHP 8.4.29. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Added PHP 8.5.14. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Added `ext-amqp` 2.3.0. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Added `ext-blackfire` 2026.12.2. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Added `ext-event` 4.0.2. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Added `ext-grpc` 1.86.1. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Added `ext-mongodb` 2.6.0. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Added `ext-newrelic` 12.15.0.45. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Added `ext-phalcon` 5.24.1. ([#383](https://github.com/heroku/buildpacks-php/pull/383))

### Changed

- Updated `apache` to 2.4.72. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Updated `blackfire` to 2026.12.1. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Updated `composer` 2.2 to 2.2.34. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Updated `composer` 2.11 to 2.11.4. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Updated `nginx` to 1.30.9. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Use Composer 2.11 for bootstrapping. ([#383](https://github.com/heroku/buildpacks-php/pull/383))
- Updated `libcnb` and `libherokubuildpack` to 0.32.2. ([#377](https://github.com/heroku/buildpacks-php/pull/377))

## [1.8.1] - 2026-11-19

### Added

- Added PHP 8.2.36. ([#374](https://github.com/heroku/buildpacks-php/pull/374))
- Added PHP 8.3.37. ([#374](https://github.com/heroku/buildpacks-php/pull/374))
- Added PHP 8.4.28. ([#374](https://github.com/heroku/buildpacks-php/pull/374))
- Added PHP 8.5.13. ([#374](https://github.com/heroku/buildpacks-php/pull/374))
- Added `ext-blackfire` 2026.11.2. ([#374](https://github.com/heroku/buildpacks-php/pull/374))
- Added `ext-newrelic` 12.13.0.43. ([#374](https://github.com/heroku/buildpacks-php/pull/374))
- Added `ext-ev` 1.3.1. ([#374](https://github.com/heroku/buildpacks-php/pull/374))

## [1.8.0] - 2026-11-18

### Changed

- Updated `nginx` to 1.30.7. ([#372](https://github.com/heroku/buildpacks-php/pull/372))

## [1.7.1] - 2026-11-12

### Added

- Added `ext-blackfire` 2026.11.1. ([#369](https://github.com/heroku/buildpacks-php/pull/369))
- Added `ext-event` 3.2.0. ([#369](https://github.com/heroku/buildpacks-php/pull/369))
- Added `ext-mongodb` 2.5.7. ([#369](https://github.com/heroku/buildpacks-php/pull/369))

### Changed

- Updated `apache` to 2.4.71. ([#369](https://github.com/heroku/buildpacks-php/pull/369))
- Updated `blackfire` to 2026.11.0. ([#369](https://github.com/heroku/buildpacks-php/pull/369))
- Updated `composer` 2.11 to 2.11.2. ([#369](https://github.com/heroku/buildpacks-php/pull/369))
- Updated `composer` 2.2 to 2.2.32. ([#369](https://github.com/heroku/buildpacks-php/pull/369))

## [1.7.0] - 2026-10-29

### Added

- Added `ext-grpc` 1.85.0. ([#365](https://github.com/heroku/buildpacks-php/pull/365))
- Added `ext-newrelic` 12.12.0.41. ([#365](https://github.com/heroku/buildpacks-php/pull/365))
- Added `ext-blackfire` 2026.10.4. ([#365](https://github.com/heroku/buildpacks-php/pull/365))
- Added `composer` 2.11.0. ([#365](https://github.com/heroku/buildpacks-php/pull/365))

### Changed

- Composer's `preferred-install` config is now respected, since `composer install` is no longer run with `--prefer-dist`, so packages configured as `source` or `auto` are now installed from source (the Composer default remains `dist`). ([#364](https://github.com/heroku/buildpacks-php/pull/364))
- Updated `composer` 2.2 to 2.2.31. ([#365](https://github.com/heroku/buildpacks-php/pull/365))
- Updated `blackfire` to 2026.10.2. ([#365](https://github.com/heroku/buildpacks-php/pull/365))

## [1.6.11] - 2026-10-21

### Added

- PHP/8.2.35
- PHP/8.3.36
- PHP/8.4.27
- PHP/8.5.12
- ext-blackfire/2026.10.2
- ext-mongodb/1.21.12
- ext-mongodb/2.5.5
- ext-phalcon/5.23.0
- Apache/2.4.69
- nginx/1.30.6
- librdkafka/2.16.0
- blackfire/2026.10.0

### Fixed

- Patched PHP 8.1.34 for CVE-2026-109618 and CVE-2026-109619 using the PHP project's backport for end-of-life versions.

## [1.6.10] - 2026-10-05

### Changed

- Updated libcnb to 0.32.0, which includes OpenTelemetry crate upgrades. ([#355](https://github.com/heroku/buildpacks-php/pull/355))
- Switched to the faster `zlib-rs` backend for decompressing downloads. ([#354](https://github.com/heroku/buildpacks-php/pull/354))

## [1.6.9] - 2026-09-25

### Added

- PHP/8.2.34
- PHP/8.3.35
- PHP/8.4.26
- PHP/8.5.11
- ext-blackfire/2026.9.2
- ext-grpc/1.84.0
- ext-mongodb/1.21.10
- ext-mongodb/2.5.3
- ext-newrelic/12.11.0.40
- ext-phalcon/5.22.0
- nginx/1.30.5
- librdkafka/2.15.1
- blackfire/2026.9.1

## [1.6.8] - 2026-09-04

### Added

- PHP/8.4.25
- PHP/8.5.10
- ext-mongodb/1.21.7
- ext-mongodb/2.4.1
- ext-grpc/1.83.1
- ext-phalcon/5.20.3
- ext-newrelic/12.10.0.39
- ext-blackfire/2026.8.8
- blackfire/2026.8.1
- Composer/2.2.30
- Composer/2.10.3

## [1.6.7] - 2026-07-31

### Added

- PHP/8.2.33
- PHP/8.3.33
- PHP/8.4.24
- PHP/8.5.9
- ext-event/3.1.6
- ext-grpc/1.83.0
- ext-newrelic/12.9.0.38
- ext-phalcon/5.17.0
- ext-blackfire/2026.7.1
- blackfire/2026.7.0
- nginx/1.30.4
- `ext-phalcon` is now available on Heroku-26 (PHP 8.4 and 8.5).

## [1.6.6] - 2026-07-08

### Added

- PHP/8.2.32
- PHP/8.3.32
- PHP/8.4.23
- PHP/8.5.8
- ext-grpc/1.82.0
- ext-newrelic/12.8.0.37
- ext-blackfire/2026.7.0
- ext-phalcon/5.16.0
- blackfire/2026.6.1
- nginx/1.30.3
- Composer/2.10.2
- librdkafka/2.15.0

## [1.6.5] - 2026-07-08

### Changed

- Updated libcnb to 0.31.0, which includes OpenTelemetry crate upgrades. ([#330](https://github.com/heroku/buildpacks-php/pull/330))

## [1.6.4] - 2026-06-09

### Added

- PHP/8.5.7
- PHP/8.4.22
- ext-blackfire/2026.5.0
- ext-mongodb/2.3.3
- ext-newrelic/12.7.0.36
- ext-grpc/1.81.0
- ext-phalcon/5.13.0
- Composer/2.10.1
- Apache/2.4.68
- Composer/2.2.28
- Composer/2.9.8
- blackfire/2026.6.0
- librdkafka/2.14.2

## [1.6.3] - 2026-05-26

### Added

- nginx/1.30.2

## [1.6.2] - 2026-05-21

### Added

- nginx/1.30.1

## [1.6.1] - 2026-05-12

### Added

- PHP/8.5.6
- PHP/8.4.21
- PHP/8.3.31
- PHP/8.2.31
- ext-blackfire/2026.4.1
- ext-mongodb/2.3.1
- Apache/2.4.67
- blackfire/2026.4.2
- librdkafka/2.14.1

## [1.6.0] - 2026-04-17

### Added

- Added support for Ubuntu 26.04 (and thus Heroku-26 / `heroku/builder:26`). ([#303](https://github.com/heroku/buildpacks-php/pull/303))

### Changed

- Rebuilt Apache 2.4.66 with updated APR (1.6.3 -> 1.7.6) and APR-util (1.6.1 -> 1.6.3). ([#303](https://github.com/heroku/buildpacks-php/pull/303))

## [1.5.2] - 2026-04-15

### Added

- PHP/8.5.5
- PHP/8.4.20
- ext-blackfire/2026.4.0
- ext-grpc/1.80.0
- ext-newrelic/12.6.0.34
- ext-phalcon/5.11.1
- nginx/1.30.0
- Composer/2.2.27
- Composer/2.9.7
- blackfire/2026.4.1
- librdkafka/2.14.0

## [1.5.1] - 2026-03-17

### Added

- PHP/8.4.19
- PHP/8.5.4
- ext-blackfire/1.92.60
- ext-ev/1.2.3
- ext-mongodb/1.21.5
- ext-grpc/1.78.0
- ext-newrelic/12.5.0.30
- ext-mongodb/2.2.1
- Composer/2.9.5
- nginx/1.28.2
- librdkafka/2.13.2
- blackfire/2026.3.0

## [1.5.0] - 2026-03-17

### Added

- Read memory limits from cgroups (v1 or v2) in boot scripts
- Read CPU core count from cgroups (v1 or v2) via `nproc` in boot scripts

### Changed

- Switch to new S3 bucket for platform repositories with unified packages for CNB and Classic PHP buildpacks

## [1.4.0] - 2026-03-02

### Changed

- Changed the S3 URLs used for downloads to use AWS' dual-stack (IPv6 compatible) endpoint. ([#285](https://github.com/heroku/buildpacks-php/pull/285))

## [1.3.3] - 2026-02-18

### Added

- PHP/8.4.18
- PHP/8.5.3

### Changed

- Ensure deterministic ordering for generated platform `composer.json` requirements ([#277](https://github.com/heroku/buildpacks-php/pull/277))

## [1.3.2] - 2026-01-15

### Added

- PHP/8.3.30
- PHP/8.4.17
- PHP/8.5.2
- ext-phalcon/5.10.0
- ext-amqp/2.2.0
- Nginx/1.28.1
- Composer/2.2.26
- Composer/2.9.3
- librdkafka/2.13.0

## [1.3.1] - 2025-12-19

### Added

- PHP/8.1.33
- PHP/8.2.30
- PHP/8.3.29
- PHP/8.4.16
- PHP/8.5.1
- ext-apcu/5.1.28

### Changed

- Apache/2.4.66

### Fixed

- Composer platform installer plugin produces (invisible) PHP 8.4 deprecation notice

## [1.3.0] - 2025-12-12

### Added

- ext-oauth/2.0.10
- ext-imagick/3.8.1
- PHP/8.5.0

### Changed

- Use PHP 8.4 for bootstrapping

## [1.2.0] - 2025-11-22

### Added

- PHP/8.3.28
- PHP/8.4.15
- ext-ev/1.2.2
- ext-redis/6.3.0
- Composer/2.9.2

### Changed

- Filter output from Composer on platform installation failure for better readability (for parity with the Classic buildpack)
- Explicitly handle newly introduced `name` field in `composer.json` (version 2.9+) `repositories` definitions

## [1.1.0] - 2025-10-27

### Changed

- Drop use of Classic buildpack repository (for Composer installer plugin and web server boot scripts and configs) during platform packages installation
- Output filtered, "human-readable" progress info during platform packages installation

## [1.0.10] - 2025-10-24

### Added

- PHP/8.3.27
- PHP/8.4.14
- ext-mongodb/1.21.2
- ext-mongodb/2.1.4
- ext-memcached/3.4.0
- ext-grpc/1.76.0
- librdkafka/2.12.1

## [1.0.9] - 2025-09-30

### Added

- PHP/8.3.26
- PHP/8.4.13
- ext-grpc/1.75.0
- Composer/2.8.12

## [1.0.8] - 2025-09-04

### Added

- PHP/8.3.25
- PHP/8.4.12
- ext-apcu/5.1.27
- ext-raphf/2.0.2
- librdkafka/2.11.1
- Composer/2.8.11

## [1.0.7] - 2025-08-14

### Changed

- Retry downloads during bootstrapping ([#226](https://github.com/heroku/buildpacks-php/pull/226))
- Consistent handling of "non-URL" URLs (SSH-style or path) in `composer.json`/`composer.lock` repositories and package `source`s/`dist`s ([#105](https://github.com/heroku/buildpacks-php/issue/105), [#187](https://github.com/heroku/buildpacks-php/issue/187), [#208](https://github.com/heroku/buildpacks-php/pull/208))
- Support object-style notation of repositories in composer.json ([#209](https://github.com/heroku/buildpacks-php/pull/209))

## [1.0.6] - 2025-07-31

### Added

- PHP/8.3.24
- PHP/8.4.11
- ext-grpc/1.74.0
- ext-apcu/5.1.25
- Composer/2.8.10
- Apache/2.4.65

## [1.0.5] - 2025-07-04

### Added

- PHP/8.1.33
- PHP/8.2.29
- PHP/8.3.23
- PHP/8.4.10
- ext-mongodb/2.1.1
- ext-mongodb/1.21.1
- librdkafka/2.11.0

## [1.0.4] - 2025-06-13

### Added

- PHP/8.3.22
- PHP/8.4.8
- ext-mongodb/2.1.0
- ext-grpc/1.73.0
- librdkafka/2.10.1

## [1.0.3] - 2025-05-15

### Added

- PHP/8.3.21
- PHP/8.4.7
- ext-phalcon/5.9.3
- ext-grpc/1.72.0
- ext-uuid/1.3.0
- librdkafka/2.10.0
- Nginx/1.28.0
- Composer/2.8.9

### Fixed

- Nginx fails to start ([#186](https://github.com/heroku/buildpacks-php/issues/186))

## [1.0.2] - 2025-05-13

### Changed

- Drop support for heroku-20 ([#197](https://github.com/heroku/buildpacks-php/pull/197))
- Use repository snapshots for platform packages ([#197](https://github.com/heroku/buildpacks-php/pull/197))

### Fixed

- Installation of multiple "polyfill" packages fails due to reused Command struct ([#197](https://github.com/heroku/buildpacks-php/pull/197))

## [1.0.1] - 2025-04-29

### Fixed

- Errors from command executions now include the command being run in addition to the exit status. ([#180](https://github.com/heroku/buildpacks-php/pull/180))

## [1.0.0] - 2025-04-28

### Changed

- Update build output style. ([#171](https://github.com/heroku/buildpacks-php/pull/171))

## [0.2.4] - 2025-04-10

### Fixed

- Fix `composer.lock` parsing when "dist" key contains a `"type": "path"`. ([#176](https://github.com/heroku/buildpacks-php/pull/176))
- All raw file system errors now include the filenames via the `fs-err` crate. ([#174](https://github.com/heroku/buildpacks-php/pull/174))

## [0.2.3] - 2025-04-08

### Fixed

- The "scripts" key in `composer.json` no longer fails when provided with an object as a sub-value. ([#168](https://github.com/heroku/buildpacks-php/pull/168))

## [0.2.2] - 2025-04-03

### Changed

- Updated libcnb to 0.28.1, which includes tracing improvements/fixes. ([#165](https://github.com/heroku/buildpacks-php/pull/165))

## [0.2.1] - 2025-02-28

### Changed

- Enabled `libcnb`'s `trace` feature. ([#154](https://github.com/heroku/buildpacks-php/pull/154))

## [0.2.0] - 2024-06-04

### Added

- Add PHP/8.3, update PHP runtimes, extensions, Composers, web servers (#104)
- Support Ubuntu 24.04 (and, as a result, Heroku-24 and `heroku/builder:24`)
- Support `arm64` CPU architecture (Ubuntu 24.04 / Heroku-24 only)

### Changed

- Use Buildpack API 0.10 (requires `lifecycle` 0.17 or newer)
- `buildpack.toml` declaration of `[[stacks]]` has been replaced with `[[targets]]`, currently supporting Ubuntu 20.04 and 22.04 (both `amd64`)
- Bump versions of Composer and minimal PHP for bootstrapping to 2.7.6 and 8.3.7

### Fixed

- Strings should be allowed as values in `scripts` object in `composer.json` ([#90](https://github.com/heroku/buildpacks-php/issues/90))

## [0.1.2] - 2023-10-24

### Changed

- Updated buildpack display name and description. ([#57](https://github.com/heroku/buildpack-php/pull/57))

## [0.1.1] - 2023-06-30

### Added

- Initial implementation

[unreleased]: https://github.com/heroku/buildpacks-php/compare/v1.9.0...HEAD
[1.9.0]: https://github.com/heroku/buildpacks-php/compare/v1.8.1...v1.9.0
[1.8.1]: https://github.com/heroku/buildpacks-php/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/heroku/buildpacks-php/compare/v1.7.1...v1.8.0
[1.7.1]: https://github.com/heroku/buildpacks-php/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/heroku/buildpacks-php/compare/v1.6.11...v1.7.0
[1.6.11]: https://github.com/heroku/buildpacks-php/compare/v1.6.10...v1.6.11
[1.6.10]: https://github.com/heroku/buildpacks-php/compare/v1.6.9...v1.6.10
[1.6.9]: https://github.com/heroku/buildpacks-php/compare/v1.6.8...v1.6.9
[1.6.8]: https://github.com/heroku/buildpacks-php/compare/v1.6.7...v1.6.8
[1.6.7]: https://github.com/heroku/buildpacks-php/compare/v1.6.6...v1.6.7
[1.6.6]: https://github.com/heroku/buildpacks-php/compare/v1.6.5...v1.6.6
[1.6.5]: https://github.com/heroku/buildpacks-php/compare/v1.6.4...v1.6.5
[1.6.4]: https://github.com/heroku/buildpacks-php/compare/v1.6.3...v1.6.4
[1.6.3]: https://github.com/heroku/buildpacks-php/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/heroku/buildpacks-php/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/heroku/buildpacks-php/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/heroku/buildpacks-php/compare/v1.5.2...v1.6.0
[1.5.2]: https://github.com/heroku/buildpacks-php/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/heroku/buildpacks-php/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/heroku/buildpacks-php/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heroku/buildpacks-php/compare/v1.3.3...v1.4.0
[1.3.3]: https://github.com/heroku/buildpacks-php/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/heroku/buildpacks-php/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/heroku/buildpacks-php/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/heroku/buildpacks-php/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heroku/buildpacks-php/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heroku/buildpacks-php/compare/v1.0.10...v1.1.0
[1.0.10]: https://github.com/heroku/buildpacks-php/compare/v1.0.9...v1.0.10
[1.0.9]: https://github.com/heroku/buildpacks-php/compare/v1.0.8...v1.0.9
[1.0.8]: https://github.com/heroku/buildpacks-php/compare/v1.0.7...v1.0.8
[1.0.7]: https://github.com/heroku/buildpacks-php/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/heroku/buildpacks-php/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/heroku/buildpacks-php/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/heroku/buildpacks-php/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/heroku/buildpacks-php/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/heroku/buildpacks-php/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/heroku/buildpacks-php/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/heroku/buildpacks-php/compare/v0.2.4...v1.0.0
[0.2.4]: https://github.com/heroku/buildpacks-php/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/heroku/buildpacks-php/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/heroku/buildpacks-php/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/heroku/buildpacks-php/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/heroku/buildpacks-php/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/heroku/buildpacks-php/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/heroku/buildpacks-php/releases/tag/v0.1.1
