# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-02-10

### Changed

- Bumped `ic-cdk` to v0.19.
- Added `canister-release` build profile.

## [0.1.0-beta.1] - 2025-08-21

### Added

- Initial implementation of the proxy canister.
- `proxy` method that forwards calls to target canisters with optional cycles.
- Ingress message inspection that restricts calls to controllers only.
- Candid interface definition.
