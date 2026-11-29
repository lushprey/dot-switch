# dot-switch — File Structure

This page explains what each source code file does. It's written for someone who wants to understand or modify the tool but may not know Rust.

> **Quick language note:** dot-switch is written in **Rust**, a systems programming language. Source files end in `.rs`. The project uses Cargo (Rust's build tool and package manager), configured in `Cargo.toml`.

---

## Top-level files and folders

| File/Folder | Purpose |
|---|---|
| `Cargo.toml` | Project configuration: dependencies, version, build settings |
| `Cargo.lock` | Locked versions of all dependencies (auto-generated) |
| `README.md` | User-facing overview and installation instructions |
| `CHANGELOG.md` | History of changes by version |
| `LICENSE` | MIT license |
| `flake.nix` | Nix package configuration |
| `dist-workspace.toml` | cargo-dist configuration (for building releases) |
| `packaging/` | Windows installer (WiX) configuration |
| `assets/` | Images, icons, etc. |
| `src/` | All the Rust source code |
| `tests/` | Integration tests |
| `target/` | Compiled output (ignored by git) |
| `.github/` | GitHub Actions workflows (CI/CD, releases) |
| `.gitignore` | Files git should ignore |

---

## Source code files (`src/`)

Each file handles one area of responsibility:

### `main.rs` — The entry point

This is where the program starts. It:
1. Parses command-line arguments
2. Sets up logging
3. Decides whether to run a subcommand or launch the interactive TUI
4. Calls the appropriate function for each command (`init`, `use`, `list`, etc.)
5. Prints results to the terminal

### `lib.rs` — The library facade

Re-exports all modules so they can be used by `main.rs` and by integration tests. It's like a table of contents for the code.

### `cli.rs` — Command-line interface definition

Defines all the commands and flags using a Rust library called `clap`. This file:
- Lists every subcommand (`init`, `use`, `list`, `diff`, etc.)
- Defines what flags each command accepts (`--backup`, `--dry-run`, `--only`, etc.)
- Sets up aliases (e.g. `switch` is an alias for `use`, `ls` is an alias for `list`)
- Provides helper functions like `resolve_editor()` (finds your text editor)

### `config.rs` — Global configuration

Handles `config.toml` — dot-switch's own settings file. This file:
- Defines the `Config` struct (profiles repo path, backup retention, presets)
- Loads config from disk, or writes a default if it doesn't exist
- Validates that paths are absolute
- Provides paths to config, state, backups, and log files
- Defines `PresetConfig` (reload rules for specific programs)
- Includes built-in presets for Hyprland and Quickshell (disabled by default)

### `manifest.rs` — Profile manifest parsing

Handles the `dot-switch.toml` file inside each profile. This file:
- Defines `Manifest` (name, description, list of files)
- Defines `FileMapping` (source path, target path)
- Loads a manifest from a profile folder
- Validates that paths don't use `..` or absolute paths (safety check)
- Provides `source_path()` and `target_path()` to compute absolute paths
- Filters files by `--only` selector

### `switch.rs` — The core switch engine

This is the heart of dot-switch. It knows nothing about CLI or TUI — it just applies manifests. This file:
- `apply_profile()` — symlinks every file in a profile into `~/.config/`
- `diff_profile()` — previews what a switch would do (dry-run)
- `list_profiles()` — discovers all profiles in the repo
- `apply_all()` — applies every profile at once
- `revert()` — switches to the previous profile from history
- `snapshot_paths()` — manually backs up files
- `SwitchReport` — summarizes what happened (created, replaced, skipped, backed up, reloaded)
- `SwitchOptions` — configuration for how to switch (backup, dry-run, reload flags)
- `run_reloads()` — runs reload commands when matching files change
- `xdg_config_home()` — finds your `~/.config/` directory

### `backup.rs` — Backup logic

Handles saving copies of files before they're replaced. This file:
- `Backup::create()` — makes a timestamped backup folder
- `snapshot_file()` — copies one file or symlink into the backup folder
- `prune()` — deletes backup folders older than the retention period

### `state.rs` — Persistent state

Manages `state.json` — remembers current profile and history. This file:
- `State` struct (current profile, history ring buffer)
- `load()` / `save()` — read and write state to disk
- `record_switch()` — remembers that a profile was activated
- `revert()` — pops the most recent profile from history
- History is capped at 20 entries (oldest dropped)

### `presets.rs` — Built-in presets

Defines the default reload presets that ship with dot-switch (Hyprland and Quickshell, both disabled). These get written into `config.toml` on first `init`.

### `tui.rs` — Interactive text user interface

The full-screen menu that runs when you type `dot-switch` with no arguments. This file:
- Uses the `ratatui` library for terminal UI and `crossterm` for keyboard input
- Shows a fuzzy-searchable list of profiles
- Shows a live diff preview on the right side
- Handles keyboard input (↑/↓ navigate, type to filter, Enter to switch, q to quit)

### `util.rs` — General helpers

Utility functions used throughout the program:
- `expand_path()` — expands `~` and `$ENV_VAR` in paths
- `normalize()` — cleans up `.` and `..` in paths
- `ensure_dir()` — creates a directory if it doesn't exist
- `read_symlink_target()` — reads where a symlink points
- `atomic_symlink()` — creates a symlink, removing existing file first
- `init_logging()` — sets up debug logging
- `copy_dir_recursive()` — copies a folder tree
- `walk_files()` — lists all files in a folder

---

## How data flows (simplified)

When you run `dot-switch use dark`:

```
main.rs
  └── parses "use dark"
      └── cli.rs defines the `Use` command
          └── switch.rs `apply_profile()`:
              ├── manifest.rs loads `profiles/dark/dot-switch.toml`
              ├── switch.rs checks each file:
              │     ├── Is the source file present?
              │     ├── Is it already symlinked correctly? (skip if so)
              │     └── util.rs `atomic_symlink()` creates/replaces symlink
              ├── backup.rs saves old files first (if --backup)
              ├── presets check — should a reload command run?
              ├── state.rs records "dark" as current profile
              └── returns a SwitchReport
              main.rs prints the report to your terminal
```

---

## Key data types (structs)

| Struct | Where defined | What it represents |
|---|---|---|
| `Config` | `config.rs` | Global settings from `config.toml` |
| `PresetConfig` | `config.rs` | One reload rule (e.g. hyprland) |
| `Manifest` | `manifest.rs` | One profile's `dot-switch.toml` |
| `FileMapping` | `manifest.rs` | One file's source → target mapping |
| `State` | `state.rs` | Current profile + history |
| `SwitchReport` | `switch.rs` | Result of a switch (what changed) |
| `FileResult` | `switch.rs` | Result for one file (created/replaced/skipped) |
| `Outcome` | `switch.rs` | What happened to one file |
| `SwitchOptions` | `switch.rs` | Options for how to switch |
| `Backup` | `backup.rs` | A timestamped backup folder |

---

## Dependencies (external libraries)

| Crate | Purpose |
|---|---|
| `clap` | Parses command-line arguments |
| `clap_complete` | Generates shell completions |
| `serde` / `serde_json` | Reading/writing JSON |
| `toml` | Reading/writing TOML files |
| `dirs` | Finding standard folders (config, state, etc.) |
| `anyhow` / `thiserror` | Error handling |
| `tracing` / `tracing-subscriber` | Logging |
| `ratatui` | Terminal UI (the interactive menu) |
| `crossterm` | Cross-terminal keyboard/screen handling |
| `glob` | Wildcard pattern matching for reload rules |
| `shellexpand` | Expanding `~` and `$ENV` in paths |
| `chrono` | Dates and timestamps |
| `uuid` | Unique identifiers |

---

## Tests (`tests/`)

| File | What it tests |
|---|---|
| `switch_integration.rs` | Tests the switch engine end-to-end using temporary folders |

---

## Build configuration (`Cargo.toml`)

Key sections explained simply:

- **`[package]`** — Project metadata (name, version, description, license)
- **`[[bin]]`** — The executable binary: `src/main.rs`
- **`[lib]`** — The library: `src/lib.rs`
- **`[dependencies]`** — External libraries the project uses
- **`[dev-dependencies]`** — Libraries only needed for testing
- **`[profile.release]`** — Optimizations for building the final, fast binary
- **`[package.metadata.binstall]`** — Configuration for precompiled binary distribution

---

*Next: [Making Changes](08-making-changes.md) — a guide to modifying dot-switch, even if you're new to Rust.*