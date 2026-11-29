# dot-switch — Command Reference

This page documents every command and flag in dot-switch. Think of it as a lookup table you can come back to.

## How to read this reference

- `<name>` means you need to supply a value (like a profile name)
- `[flag]` means an optional flag
- Commands are shown as you would type them in your terminal
- Every command also supports `-h` or `--help` for built-in help

---

## Global options

These work on every command:

| Option | Short | What it does |
|---|---|---|
| `--verbose` | `-v` | Show more detailed output (useful for debugging) |
| `--help` | `-h` | Show help text |
| `--version` | `-V` | Show the version number |

---

## Commands

### `dot-switch` (no subcommand) — Open the interactive menu

Running dot-switch with no arguments launches a visual, full-screen menu:

- **Type** to filter profiles by name (fuzzy search)
- **↑ / ↓** to move up and down the list
- **Enter** to switch to the selected profile
- **q** to quit

The right side shows a live preview of what switching would do.

---

### `dot-switch init` — Set up dot-switch for the first time

Creates the default config file and directory structure:

- Writes `~/.config/dot-switch/config.toml` with default settings
- Creates `~/.config/dot-switch/profiles/` folder
- Creates state and backups directories

Run this once after installing. You only need to run it again if you delete your config and want to restore defaults.

---

### `dot-switch use <name>` — Switch to a profile

This is the main command. It applies a profile by creating symlinks from your `~/.config/` to the files in that profile.

**Flags:**

| Flag | Short | What it does |
|---|---|---|
| `--only <PATH>` | | Only apply one specific file from the profile (matches `source` or `target` in the manifest) |
| `--backup` | | Save copies of current files before replacing them (safety net) |
| `--dry-run` | | Show what would happen without making any changes |
| `--no-reload` | | Skip reload commands even if enabled in config |
| `--reload` | | Force reload commands even if disabled in config |

**Example:**

```bash
# Switch to the "dark" profile
dot-switch use dark

# Only switch the hyprland config, not quickshell
dot-switch use dark --only hypr/hyprland.conf

# Back up current files before switching (recommended the first time)
dot-switch use dark --backup

# See what would happen without actually doing it
dot-switch use dark --dry-run
```

There is also an alias: `dot-switch switch <name>` does the same thing.

---

### `dot-switch apply [--dry-run]` — Apply all profiles

Ensures every profile in your repo is symlinked into `~/.config/`. Useful for "resetting everything to canonical state" — for example, after you've manually edited config files and want to restore all profiles.

**Flags:**

| Flag | What it does |
|---|---|
| `--dry-run` | Show what would happen without making changes |

---

### `dot-switch list` — List all profiles

Shows every profile in your profiles repo. The currently active profile is marked with `*`.

There is also an alias: `dot-switch ls`.

---

### `dot-switch diff <name>` — Preview a switch

Shows what `dot-switch use <name>` would change, without touching any files. This is safe to run anytime.

**Flags:**

| Flag | What it does |
|---|---|
| `--only <PATH>` | Only show changes for one specific file |

**Example output:**

```
profile `dark`: would create 2, would replace 0, already linked 0
  + hypr/hyprland.conf -> hypr/hyprland.conf
  + quickshell/config.qml -> quickshell/config.qml
```

Symbols:
- `+` = would create a new symlink
- `~` = would replace an existing file/symlink
- `=` = already correctly linked (no change)

---

### `dot-switch current` — Show the active profile

Prints the name of the currently active profile, or `(no active profile)` if none has been switched to yet.

---

### `dot-switch revert [--dry-run]` — Undo the last switch

Switches back to the profile you were using before the current one. Uses the history stored in `state.json` (up to 20 previous profiles).

**Flags:**

| Flag | What it does |
|---|---|
| `--dry-run` | Show what would happen without making changes |

---

### `dot-switch snapshot <paths...>` — Manually back up files

Saves copies of current files from `~/.config/` into a timestamped backup folder, without switching profiles. Useful as a safety net before making manual edits.

**Example:**

```bash
dot-switch snapshot hypr/hyprland.conf waybar/config
```

This saves copies of those two files to `~/.local/state/dot-switch/backups/<timestamp>/`.

---

### `dot-switch delete <name> [--force]` — Delete a profile

Permanently removes a profile and all its files from the profiles repository.

**Flags:**

| Flag | Short | What it does |
|---|---|---|
| `--force` | `-f` | Skip confirmation prompt |

**Example:**

```bash
# Delete with confirmation prompt
dot-switch delete old-profile

# Force delete without prompt
dot-switch delete old-profile --force
```

If the deleted profile is currently active, it will be cleared from the active profile (but your symlinks will remain until you switch to another profile).

---

### `dot-switch new <name> --from-live <paths...>` — Create a profile from current files

Creates a new profile by copying files from your live `~/.config/` into the profiles repo, and writes a manifest for it.

**Required flag:**

| Flag | What it does |
|---|---|
| `--from-live <PATH>` | One or more paths inside `~/.config/` to copy into the profile (can be repeated) |

**Example:**

```bash
dot-switch new my-work-setup --from-live hypr/hyprland.conf quickshell/config.qml waybar/config
```

---

### `dot-switch config [edit|show|path]` — Manage the global config

Controls dot-switch's own settings file (`~/.config/dot-switch/config.toml`).

| Subcommand | What it does |
|---|---|
| (none) / `show` | Print the current config.toml contents |
| `edit` | Open config.toml in your text editor (`$EDITOR` or `$VISUAL`, or `vi` if neither is set) |
| `path` | Print the file path to config.toml |

---

### `dot-switch paths` — Show all paths dot-switch uses

Prints the exact locations of config, state, backups, profiles repo, and XDG config home on your system. Useful for debugging or if you want to back up your profiles manually.

---

### `dot-switch completions <shell>` — Generate shell completions

Generates tab-completion scripts for your shell so you can press Tab to complete profile names and commands.

| Shell | Example |
|---|---|
| bash | `dot-switch completions bash >> ~/.bashrc` |
| zsh | `dot-switch completions zsh > ~/.zfunc/_dot-switch` |
| fish | `dot-switch completions fish > ~/.config/fish/completions/dot-switch.fish` |

---

## Symbols used in output

When dot-switch reports on files, you'll see these symbols:

| Symbol | Meaning |
|---|---|
| `+` | Created (a new symlink was made) |
| `~` | Replaced (an existing file was swapped for a symlink) |
| `=` | Already linked (the symlink was already correct, no change) |
| `?` | Unknown / would do something (dry-run only) |

---

## Common workflows

| What you want to do | Command |
|---|---|
| Set up for the first time | `dot-switch init` |
| Save current config as a profile | `dot-switch new <name> --from-live <paths>` |
| See all profiles | `dot-switch list` |
| See what a switch would do | `dot-switch diff <name>` |
| Switch to a profile | `dot-switch use <name>` |
| Switch safely (with backup) | `dot-switch use <name> --backup` |
| Undo the last switch | `dot-switch revert` |
| See which profile is active | `dot-switch current` |
| Open the visual menu | `dot-switch` |
| Edit global settings | `dot-switch config edit` |
| Delete a profile | `dot-switch delete <name>` |

---

*Next: [Configuration Guide](05-configuration.md) — deep dive into config.toml and profile manifests.*