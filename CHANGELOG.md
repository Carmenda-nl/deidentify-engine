# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.2-beta] - 2026-12-16

### Changed

- Json output of preview rows

## [1.1.1] - 2026-12-15

### Added

- Write engine details in log [LVD-419]

### Changed

- Replace mypy typing with ty

### Fixed

- Standalone still accepts unsecure gateway

## [1.1.0] - 2026-11-03

### Changed

- Remove datakey processing from engine
- Preload model & slim down metrics in api return
- UV update packages

### Fixed

- Model init not measured [LVD-356]
- Ignoring clientname column when no datakey

## [1.0.6] - 2026-09-11

### Fixed

- Unexpected argument 'dtype' [LVD-348]
- Fix makefile
- Missing model in build

## [1.0.5] - 2026-09-02

### Changed

- Change shared workflow location & update makefile with readme

### Fixed

- Missing packages for excel support [LVD-339]
- Input_cols split with spaces  mismatch [LVD-344]

## [1.0.4] - 2026-08-04

### Fixed

- Double run on workflow
- Version still reports beta after promoting to stable

## [1.0.3] - 2026-08-03

### Fixed

- Remove dublicate promote-beta-to-stable action

## [1.0.2] - 2026-07-31

### Fixed

- Last version run & update workflows
- Workflow write permissions not set
- Prepare-stable workflow fired on 1 permission

## [1.0.1] - 2026-07-27

### Fixed

- Version file not properly updated

## [1.0.0] - 2026-07-17

### Added

- Import project config, core utils, api config, and tests
- API run entrypoint with Python 3.9 compatibility fixes
- Bruno collection to test api endpoints
- Readme with updated license
- Build script and CI test workflow
- Deidentify handler with tests
- Shared deidentify instance manager
- Correct tags to terminal output & tracker
- Mypy lint fixes & missing stubs
- Shared workflows for beta and stable release
- Mypy lint fixes & missing stubs

### Changed

- Setup uv environment, deidentify pipeline (py3.9), and docker
- Wire deidentify handler to shared instance manager
- Refactor handler
- Update readme
- Version 1.0.0-beta
- Increase chunk size
- Wire deidentify handler to shared instance manager
- Update readme
- Prepare v1.0.0-beta (chunk size, workflow fixes, data collection)

### Fixed

- Worker logger, license header, and lint cleanup
- Deidentify pandas warning not silenced
- Long progress updates fixed
- Collect deidentify needed data files
- Deidentify pandas warning not silenced
- Long progress updates fixed

## [v0.0.1] - 2026-07-14

### Initial Release

- REST API for text pseudonymization using Deidentify and FastAPI
- Polars-based high-performance vectorized data processing
- Automatic OpenAPI/Swagger documentation
- Build on Python 3.9
