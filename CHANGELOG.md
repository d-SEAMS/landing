# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This repository tags aligned landing snapshots (`v2.18.4`, `v2.18.5`, `v2.18.7`, `v2.18.8`, `v2.20.0`, `v2.20.2`, `v2.20.3`, `v2.20.4`) tracking `d-SEAMS` release waves.

## [Unreleased]

## [2.20.4] - 2026-12-24

### Changed

- Aligned `index.html` JSON-LD `softwareVersion` and the engine panel, `install.json`, `llms.txt`, and `llms-full.txt` with `seams-core` `v2.20.4`. `PydSEAMSlib` and `Dseams.jl` stay at `v2.20.3`, and the other language bindings at `v2.20.1`. All of them compute the same results.

## [2.20.3] - 2026-12-24

### Changed

- Aligned `index.html` JSON-LD `softwareVersion` and install panels, `install.json`, `llms.txt`, and `llms-full.txt` with `seams-core`, `PydSEAMSlib`, and `Dseams.jl` `v2.20.3`. The other language bindings (`dseams-rs`, `dseams-r`, `yodaStruct`, `dseams-fortran`) stay at `v2.20.1`, which computes the same results.

## [2.20.2] - 2026-12-23

### Added

- The R panel names the R-universe binaries for Windows, macOS and webR.

### Changed

- Aligned `index.html` JSON-LD `softwareVersion` and install panels, `install.json`, `llms.txt`, and `llms-full.txt` with `seams-core` and `PydSEAMSlib` `v2.20.2`, the other language bindings (`dseams-rs`, `Dseams.jl`, `dseams-r`, `yodaStruct`, `dseams-fortran`) `v2.20.1`, and `linkcell` `v0.8.8`.
- `install.json` names `dseams-plumed` `v0.5.6`, which counts correctly in tilted boxes.

### Fixed

- `sitemap.xml` gives the day of the last change.

## [2.20.0] - 2026-12-22

### Changed

- Aligned `index.html` JSON-LD `softwareVersion` and install panels, `install.json`, `llms.txt`, and `llms-full.txt` with `seams-core` and all language bindings (`PydSEAMSlib`, `dseams-rs`, `Dseams.jl`, `dseams-r`, `yodaStruct`, `dseams-fortran`) `v2.20.0`, `dseams-plumed` `v0.5.5`, `linkcell` `v0.8.7`, and `rgsafemath` `v0.9.0`.
- The Julia entries point to the `v2.20.0` source, which fetches the engine of the same release on x86_64 Linux.
- The Lua panel configures a source checkout with `meson setup bbdir`. The engine needs `rgsafemath`, and `--wrap-mode=nofallback` kept Meson from fetching it.

### Added

- The rgsafemath section shows a cancellation example in Python. The registry check verifies the 0.9.0 package used in the example.

## [2.18.8] - 2026-12-19

### Changed

- Aligned `index.html` JSON-LD `softwareVersion`, `install.json`, `llms.txt`, and `llms-full.txt` with `seams-core` and all language bindings (`PydSEAMSlib`, `dseams-rs`, `Dseams.jl`, `dseams-r`, `yodaStruct`, `dseams-fortran`) `v2.18.8`, `dseams-plumed` `v0.5.5`, `linkcell` `v0.8.7`, and `rgsafemath` `v0.8.0`.

## [2.18.7] - 2026-12-19

### Changed

- Aligned `index.html` JSON-LD `softwareVersion`, `install.json`, `llms.txt`, and `llms-full.txt` with `seams-core` and all language bindings (`PydSEAMSlib`, `dseams-rs`, `Dseams.jl`, `dseams-r`, `yodaStruct`, `dseams-fortran`) `v2.18.7`, `dseams-plumed` `v0.5.4`, `linkcell` `v0.8.6`, and `rgsafemath` `v0.7.0`.

## [2.18.5] - 2026-12-17

### Changed

- Aligned landing site metadata and registry pins with `d-SEAMS` `v2.18.5` and `dseams-plumed` `v0.5.2`, integrated Snapper toggle, Antics error reporting, and eager local footer badges, and hardened `site.yml` workflow action pins.

## [2.18.4] - 2026-12-17

### Added

- Harmonized TurtleTech standards config (`.editorconfig`, `SECURITY.md`, `cog.toml`, `CHANGELOG.md`) and aligned `dseams.info` metadata with `d-SEAMS` `2.18.4`, `linkcell` `0.8.6`, and `rgsafemath` `0.6.0`.

## Pre-2.18.4

### Added

- Science-first [dseams.info](https://dseams.info/) page, with the 2.x split, stills, and a nix walkthrough.
- Standalone linkcell section, including a vesin comparison.
- Forthcoming d-SEAMS 2.0 citation, LuaRocks install notes, and a link to the 2.x release.
- `llms.txt`, `llms-full.txt`, and Content-Signal metadata tracking the current `d-SEAMS` release wave.
- JSON-LD `softwareVersion` check against `install.json`, plus external-link and DOI checks.

### Fixed

- Repository links name each upstream owner. `readcon-core` is under lode-org.
- Page descriptions and `install.json` pins track the released `seams-core` and `linkcell` versions.
- Install names follow the released CLI. Keyboard navigation is part of the public page contract.
- Python, Rust, Julia, R, Lua, Fortran, engine, PLUMED, `linkcell`, and `rgsafemath` pins track current releases. Link checks retry transient timeouts.

### Changed

- Antics analytics on the published page.
- Deploy notes describe how the static site is published when Actions is queued.
- Search metadata covers the science-first page.

### Earlier history

The first commits created the static page, the license, the favicon, and the images. Those subjects used `<area>: <summary>` rather than Conventional Commits.
