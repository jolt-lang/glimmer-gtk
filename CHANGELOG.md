# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.2] - 2026-11-23

### Fixed

- `glimmer-gtk.core` excludes `clojure.core/run!`. The namespace defines its own private `run!` (the backend's `:run`), which replaced the core one with a warning on every load.

## [0.2.1] - 2026-11-23

### Changed

- glimmer is pinned to v0.2.1.

## [0.2.0] - 2026-11-23

### Added

- `:patch-props!` is implemented and sets only the props that changed. An entry's `:text` and a checkbutton's `:active` are written only when the app's value changes from the last render, never over what the user has since typed. Props that one GTK setter takes together (window size, margins, size request) are re-sent together.

### Changed

- glimmer is pinned to v0.2.0.

### Fixed

- Setting `:width-request` and `:height-request` is now one call. Before, the second reset the first to -1.

## [0.1.3] - 2026-11-12

### Changed

- glimmer is pinned to v0.1.8. A widget gained after its siblings is now put in slot order, including when a reused container's child changes tag.

## [0.1.2] - 2026-10-15

### Changed

- glimmer is pinned to v0.1.6. (#2)
- glimmer was pinned to v0.1.4 on the way, where `swap!` on a ratom is atomic, so concurrent swaps no longer lose writes.

## [0.1.1] - 2026-09-23

### Changed

- The project is relicensed under MIT.
- glimmer is pinned to v0.1.3, which makes `make-reaction` public. The `reaction` macro needs that on jolt 0.8.11, where a private var of another namespace is refused.

### Fixed

- The test runner exited 0 on any failure, and a test namespace that failed to load counted as a clean run. It calls `System/exit` and counts load failures now.

## [0.1.0] - 2026-08-13

### Added

- The GTK4 backend for glimmer, moved out of glimmer itself. It holds everything that talks to GTK: the C bindings, the runtime enum resolution, the widget and signal registries, and the `g_application_run` loop. `glimmer-gtk.core` assembles them into the backend map `glimmer.backend` expects and registers it on load, so an application names GTK on one require line and the rest of its code is toolkit independent.
- The examples and smoke tests.
