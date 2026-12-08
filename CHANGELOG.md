# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [0.2.6] - 2026-12-09

https://github.com/bob-hq/bob-std/compare/v0.2.5...v0.2.6

## Changed

- Renamed the package from `bobstd` to `bob-c`. Import it as `bob.c` rather than `bobstd.c`.
- bob-c now requires `bob-build~=0.1.17`.

## Added

- The package now ships `py.typed`.
- `toolchain` now accepts multiple arguments per binary, such as `ccbin=["ccache", "gcc"]`.

## Fixed

- `Bundle` fields are now fully typed for pyright.


## [0.2.5] - 2026-10-18

https://github.com/bob-hq/bob-std/compare/v0.2.4...v0.2.5

## Changed

- Objects are now named by appending `.o` to the source (`main.c.o`) rather than replacing its suffix, so `a.c` and `a.S` no longer collide.


## [0.2.4] - 2026-10-06

https://github.com/bob-hq/bob-std/compare/v0.2.3...v0.2.4

## Added

- `arflags`, the flags passed to `ar`.


## [0.2.3] - 2026-08-19

https://github.com/bob-hq/bob-std/compare/v0.2.2...v0.2.3

## Added

- Support for Python 3.10.

## Fixed

- Bundles are no longer applied twice in a scope.


## [0.2.2] - 2026-08-10

https://github.com/bob-hq/bob-std/compare/v0.2.1...v0.2.2

## Added

- `Bundle.scope()` and `Bundle.sum()` are now public.

## Changed

- bobstd now requires `bob-build~=0.1.7`.


## [0.2.1] - 2026-08-04

https://github.com/bob-hq/bob-std/compare/v0.2.0...v0.2.1

## Changed

- `static_library_bundle` now puts the library target in `ldlibs` rather than its path.


## [0.2.0] - 2026-07-30

https://github.com/bob-hq/bob-std/compare/v0.1.1...v0.2.0

## Changed

- The scoped rules are now `cc`, `asm`, `ld` and `ar`, and the base rules `default_cc`, `default_asm`, `default_ld` and `default_ar` (previously `scoped_cc` and `cc`, and so on).
- `default_bundles` is replaced by `add_bundles(*bundles)`, which returns a scope.


## [0.1.1] - 2026-07-07

https://github.com/bob-hq/bob-std/compare/v0.1.0...v0.1.1

## Changed

- The C plugin now uses `plugin_scope`.


## [0.1.0] - 2026-07-06

Initial release, with a C plugin for building objects, binaries and static libraries.
