# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Personal starting points: save branding, languages, accessibility and development answers under a name, apply all or some of those groups to any project while keeping its project-specific answers, and export or import them as files. They appear next to the built-in starting points.
- CLI `--personal <file>` and `--groups <ids>` apply an exported starting point file.
- English feature inventory and prioritized roadmap in `docs/FEATURES.md`, linked from both READMEs, with implemented capabilities checked and planned additions unchecked.
- Link to the live demo at https://explainerst.sabinolab.site/ in both READMEs.

### Fixed

- GitHub Pages deployment now uses current Node 24 actions and Ubuntu 24.04 runners, avoiding the Node 20 deprecation warning and Ubuntu runner migration notices after selecting GitHub Actions as the Pages source.
- Single-language sites no longer get a language-switching test.
- Reading the material at build time only mentions the full text when the Full text block is chosen.

## [1.0.0] - 2026-11-04

### Added

- Form with four levels of detail, thirteen sections and live Markdown preview.
- Prompt in Portuguese or English, independent of the interface language.
- Optional rationale for each rule.
- Agent credit option: co-author or invisible.
- Starting points: Recommended, Interactive course, Light read, Showpiece.
- Export and import of answers as JSON; undo for reset, preset and import.
- CLI (`bin/explainer-studio.js`) sharing the browser's builder.
- Light and dark themes, keyboard and screen-reader support, mobile bottom sheet.
- Test suite with `node:test`.
