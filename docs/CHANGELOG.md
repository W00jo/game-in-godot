# Changelog

All notable changes to this project will be documented in this file. In a friendly for a reader way :)

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

- Nothing yet.

## [0.2.0] - 2026-12-26

### Changed

- Renamed repository from `game-in-godot` to `godot-repo-template` and updated description for Godot Engine 4.x+ and git.
- Switched project layout from *by type* to *by entity* structure (inspired by `rp.wtf`), isolating the Godot project root (`res://`) inside `src/`.
- Moved `global/game_manager.gd` to `src/autoload/game_manager.gd` and `config/translations.csv` to `src/shared/translations/translations.csv`.
- Replaced `placeholder.txt` files with empty `.gitkeep` markers.
- Updated `README.md` with the new directory tree, optional node-matched folder color guide, setup instructions, and source links.

### Added

- Added `raw_assets/` (git-ignored) and `storefront_assets/` folders outside `src/`, plus `addons/`, `entities/`, `levels/`, `script_templates/`, `shared/`, and `ui/` inside `src/`.
- Added `.gitattributes` to force proper GDScript/GLSL detection on GitHub and normalize LF line endings for Godot text files.
- Expanded `.gitignore` to cover `src/.godot/`, `*.translation`, editor lockfiles (`*.~lock.*#`), Blender/Affinity backups, exports, and `raw_assets/`.

### Removed

- Removed stray LibreOffice lockfile `config/.~lock.translations.csv#`.

### Fixed

- Fixed empty placeholder backticks in the `Naming conventions` table and missing `autoload/` folder in `README.md`.

---

<!-- Template guide below — keep for reference, or delete once you start shipping a game. -->

Entry example:

## [Version] - YEAR-MONTH-DAY

### ChangeType

- One change.
- Second change.
- Etc.

---

## Good practices

### Guidelines

- Changelogs are for humans, not machines!
- There should be an entry for every single version.
- The same types of changes should be grouped.
- Versions and sections should be linkable.
- Chronology inversed - the latest version comes first.
- The release date of each version is displayed.

### Types of changes

- `Added` for new features.
- `Changed` for changes in existing functionality.
- `Deprecated` for soon-to-be removed features.
- `Removed` for now removed features.
- `Fixed` for any bug fixes.
- `Security` in case of vulnerabilities.

---

## How to not get burned out

Keep an `Unreleased` section at the top to track upcoming changes.

This serves two purposes:

1. People can see what changes they might expect in upcoming releases
2. At release time, you can move the Unreleased section changes into a new release version section.

<!-- Optional version links once you start creating git tags (replace tags as needed):
[Unreleased]: https://github.com/W00jo/godot-repo-template/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/W00jo/godot-repo-template/releases/tag/v0.2.0
-->
