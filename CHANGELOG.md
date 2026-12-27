# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

- Dependency updates
  - Upgrade the `operator` chart from `7.0.1` to `7.1.1`.

- Turn off the dev Argo CD deploy step (`argo-deploy: false`). The dev Application was removed from cluster-config, so the step would fail because `argo/dev/minio-operator.yaml` is missing ([DEVSECOPS-235](https://raulstechtips.atlassian.net/browse/DEVSECOPS-235)).
- Updated harbor from prod to dev ([DEVSECOPS-197](https://raulstechtips.atlassian.net/browse/DEVSECOPS-197))

### Fixed

- [DEVSECOPS-31](https://raulstechtips.atlassian.net/browse/DEVSECOPS-31)
  - Check the image name in the chart tests, but not its exact version. A version update no longer fails the tests.

## [0.1.0] - 2026-11-08

[Unreleased]: https://github.com/raulstechtips/minio-operator/compare/0.1.0...HEAD
[0.1.0]: https://github.com/raulstechtips/minio-operator/releases/tag/0.1.0
