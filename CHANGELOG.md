# Changelog

All notable changes to this project will be documented in this file.

## [0.2.5](https://github.com/endoze/jjwt/compare/v0.2.4...v0.2.5) - 2026-12-26

### Fixed

- *(completion)* unset COMPLETE for child jj calls

### Other

- trim debug info in the dev profile

## [0.2.4](https://github.com/endoze/jjwt/compare/v0.2.3...v0.2.4) - 2026-12-10

### Other

- update Cargo.lock dependencies

## [0.2.3](https://github.com/endoze/jjwt/compare/v0.2.2...v0.2.3) - 2026-12-04

### Other

- update Cargo.lock dependencies

## [0.2.2](https://github.com/endoze/jjwt/compare/v0.2.1...v0.2.2) - 2026-11-18

### Other

- exclude repo tooling from the published crate

## [0.2.1](https://github.com/endoze/jjwt/compare/v0.2.0...v0.2.1) - 2026-11-18

### Other

- maintenance pass for dependencies, CI, and release tooling

## [0.2.0] - 2026-10-03

### Features

- *(switch)* Adopt empty bookmarks in place instead of stacking
- [**breaking**] Drop worktrunk git-isms and follow jj's model

### Bug Fixes

- *(switch)* Don't adopt root or immutable commits
- *(deps)* Pin petname-macros to match petname

### Tasks

- Configure CodeRabbit for stacked PRs


## [0.1.2] - 2026-06-16

### Features

- Improve hook ergonomics and switch resilience

### Bug Fixes

- *(shell)* Honor configured worktree path template in step commands


## [0.1.1] - 2026-05-29

### Features

- *(shell)* Add doctor, config check, dry-run, completions, and --full list columns
- *(core)* Add base revision flag and sibling worktree layout
- *(completion)* Use clap_complete dynamic engine
- *(shell)* Stream hook output and echo commands

### Bug Fixes

- *(jj)* Prevent panic when removing a workspace

### Refactoring

- *(core)* Improve type safety, error handling, and dedup utilities
- *(core)* Consolidate hook fields, dry-run types, and error handling
- Improve code quality, ergonomics, and hot-loop performance

### Tasks

- Prep crate for first crates.io publish

### Build

- *(release)* Add cross-platform binary distribution and code quality CI

