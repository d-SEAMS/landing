# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This repository has no `vX.Y.Z` release tag yet. The notes below summarize `master`.

## [Unreleased]

### Added

- Science-first [dseams.info](https://dseams.info/) page, with the 2.x split, stills, and a nix walkthrough.
- Standalone linkcell section, including a vesin comparison.
- Forthcoming d-SEAMS 2.0 citation, LuaRocks install notes, and a link to the 2.x release.
- `llms.txt`, `llms-full.txt`, and Content-Signal metadata aligned with the v2.16.3 site description.
- JSON-LD `softwareVersion` check against `install.json`, plus external-link and DOI checks.

### Fixed

- Repository links name each upstream owner. `readcon-core` is under lode-org.
- The page describes seams-core 2.14.0, and the linkcell vesin claim matches the library.
- Install names follow the released CLI. Keyboard navigation is part of the public page contract.
- Rust, engine, and PLUMED pins track the current releases. Link checks retry transient timeouts.

### Changed

- Antics analytics on the published page.
- Deploy notes describe how the static site is published when Actions is queued.
- Search metadata covers the science-first page.

### Earlier history

The first commits created the static page, the license, the favicon, and the images. Those subjects used `<area>: <summary>` rather than Conventional Commits.
