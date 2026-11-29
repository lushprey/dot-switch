# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.1] - 2026-11-29

### Fixed
- `on_exit` hooks now run when switching away from a profile: `dot-switch use`, the TUI, and `dot-switch revert` now pass the previously-active profile to the switch engine (previously `None` was always passed, so `on_exit` never fired).

## [0.2.0] - 2026-11-29

### Added
- `delete` command to remove profiles (`dot-switch delete <name> [--force]`)
- Auto-backup on every profile switch (not just with `--backup`)
- Backup pruning now always keeps at least one backup (most recent)
- Profile hooks: `on_enter` and `on_exit` fields in `dot-switch.toml` manifest
- `--all` flag for `dot-switch new` to capture all common config directories
- Build instructions in README

### Changed
- `init` now creates a `default` profile with current config automatically
- `--backup` flag now controls backup output display (backups always created)
- `new` command requires explicit `--from-live` paths unless `--all` is used

### Fixed
- Various documentation updates for new features

## [0.1.0] - 2025-01-01

### Added
- Initial public release.
- `init` — bootstrap `~/.config/dot-switch/` with default `config.toml`.
- `use <profile>` / `switch <profile>` — swap symlinks declared in profile manifest.
- `apply` — apply every profile in the repo to canonical state.
- `list` / `ls` — enumerate known profiles.
- `diff <profile>` — preview changes without writing.
- `current` — print active profile.
- `revert` — pop history ring buffer.
- `snapshot` — manual backup of current live files.
- `new <name> --from-live <paths...>` — capture live `~/.config` files as a profile.
- `config` — open global config in `$EDITOR`.
- `paths` — print XDG paths the tool uses.
- `completions <shell>` — bash/zsh/fish completion scripts (via `clap_complete`).
- Interactive TUI: fuzzy-searchable profile list with live `diff` preview pane.
- Built-in presets (disabled by default) for Hyprland and Quickshell reload.
- Path-escape validation: manifest `source`/`target` cannot use `..` or absolute paths.
- Idempotent switches: re-applying an already-active profile is a no-op.
- Optional `--backup` snapshots before each switch.
- 20-entry history ring buffer in `state.json`.

[Unreleased]: https://github.com/lushprey/dot-switch/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/lushprey/dot-switch/releases/tag/v0.2.0
[0.1.0]: https://github.com/lushprey/dot-switch/releases/tag/v0.1.0
