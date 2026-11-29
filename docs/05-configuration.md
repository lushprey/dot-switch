# dot-switch — Configuration Guide

This page covers the two kinds of configuration files in dot-switch:

1. **`config.toml`** — dot-switch's own global settings
2. **Profile manifest (`dot-switch.toml`)** — each profile's description of its files

---

## Part 1: Global config (`config.toml`)

### Where it lives

`$XDG_CONFIG_HOME/dot-switch/config.toml`
(Usually `~/.config/dot-switch/config.toml`)

It's created automatically when you run `dot-switch init`. You can edit it with `dot-switch config edit` or any text editor.

### What's in it

Here's a fully annotated example:

```toml
# Where your profiles are stored (~ and $ENV are expanded)
profiles_repo = "~/.config/dot-switch/profiles"

# How many days to keep auto-backups before deleting them.
# 0 = never delete old backups.
default_backup_keep_days = 7

# Per-program reload rules. Each section is a "preset."
# Built-ins: hyprland, quickshell. You can add your own with any name.
[presets.hyprland]
enabled = false
reload_cmd = "hyprctl reload"
reload_on_files = ["hypr/*.conf"]

[presets.quickshell]
enabled = false
reload_cmd = "pkill -SIGUSR1 quickshell"
reload_on_files = ["quickshell/**/*.qml"]

# Example: a custom preset for Waybar
[presets.waybar]
enabled = true
reload_cmd = "pkill -SIGUSR2 waybar"
reload_on_files = ["waybar/config", "waybar/style.css"]
```

### Setting-by-setting

#### `profiles_repo`

Tells dot-switch where your profiles folder is. You can use `~` for your home directory or environment variables like `$HOME`.

Default: `~/.config/dot-switch/profiles`

#### `default_backup_keep_days`

Controls automatic cleanup of old backup folders. After a switch with `--backup`, dot-switch saves copies of old files in timestamped folders under `~/.local/state/dot-switch/backups/`. This setting says how old a backup can be before it's deleted.

- `7` = delete backups older than 7 days
- `0` = never delete (keep forever)

#### `presets.<name>`

A preset tells dot-switch how to reload a program when its config changes. Each preset has:

| Field | Type | What it does |
|---|---|---|
| `enabled` | `true`/`false` | Whether this preset is active |
| `reload_cmd` | text | The shell command to run when reloading |
| `reload_on_files` | list of text | File patterns that trigger a reload when changed |

**How reload works:** When you switch to a profile, dot-switch checks which files changed (were created or replaced as symlinks). If any changed file matches a preset's `reload_on_files` patterns, and the preset is enabled, dot-switch runs the `reload_cmd`.

**Built-in presets** (shipped disabled):

| Preset | reload_cmd | reload_on_files |
|---|---|---|
| `hyprland` | `hyprctl reload` | `hypr/*.conf` |
| `quickshell` | `pkill -SIGUSR1 quickshell` | `quickshell/**/*.qml` |

They're disabled by default because many desktop setups (especially Hyprland and Quickshell on popular distros) already auto-reload when config files change. If your setup doesn't auto-reload, set `enabled = true` for the presets you need.

**Globs:** The `reload_on_files` patterns use "glob" matching (wildcards):
- `*` matches any sequence of characters within a single folder
- `**` matches across folders (e.g. `quickshell/**/*.qml` matches `quickshell/config.qml` and `quickshell/subdir/file.qml`)
- Patterns are relative to `~/.config/`

---

## Part 2: Profile manifest (`dot-switch.toml`)

### Where it lives

Inside each profile folder:
`$XDG_CONFIG_HOME/dot-switch/profiles/<profile-name>/dot-switch.toml`

### What's in it

Here's an annotated example:

```toml
name = "dark"
description = "Dark theme for Hyprland and Quickshell"

[[files]]
source = "hypr/hyprland.conf"
target = "hypr/hyprland.conf"

[[files]]
source = "quickshell/config.qml"
target = "quickshell/config.qml"

[[files]]
source = "waybar/config"
target = "waybar/config"
```

### Field-by-field

#### `name` (required)

The profile's name. This is what you use with `dot-switch use <name>`. Must not be empty.

#### `description` (optional, default empty)

A human-readable description of what this profile is for. Shown in the manifest file but not used by dot-switch's logic.

#### `on_enter` (optional, default empty)

A shell command to run **after** this profile's symlinks are created when switching **to** this profile. Useful for notifications, restarting services, etc.

```toml
on_enter = "notify-send 'Activated dark theme'"
```

#### `on_exit` (optional, default empty)

A shell command to run **before** this profile's symlinks are removed when switching **away from** this profile. Useful for cleanup, saving state, etc.

```toml
on_exit = "pkill -USR1 my-daemon"
```

#### `[[files]]` (list, optional)

Each `[[files]]` block is one file mapping. It has two fields:

| Field | What it means |
|---|---|
| `source` | Path to the real file **inside the profile folder** |
| `target` | Where the symlink goes **inside `~/.config/`** |

Both must be **relative paths** (no leading `/`). They cannot use `..` to go up directories — this is a safety check to prevent files from being written outside their allowed areas.

By convention, `source` and `target` are usually the same (e.g. both `hypr/hyprland.conf`), but they don't have to be. You could store a file as `source = "hyprland-dark.conf"` inside the profile and symlink it to `target = "hypr/hyprland.conf"` in your live config.

---

## Part 3: State file (`state.json`)

### Where it lives

`$XDG_STATE_HOME/dot-switch/state.json`
(Usually `~/.local/state/dot-switch/state.json`)

### What's in it

This file is managed automatically by dot-switch. You generally don't need to edit it, but here's what it contains:

```json
{
  "current": "dark",
  "history": ["light", "work", "dark"]
}
```

- `current`: The name of the active profile (or `null` if none)
- `history`: Previously active profiles, newest first. Maximum 20 entries. Older entries are dropped.

This powers:
- `dot-switch current` — reads `current`
- `dot-switch revert` — pops from `history` and switches to it

---

## Part 4: Editing tips

### Use `dot-switch config edit`

This opens `config.toml` in your preferred text editor. It uses `$VISUAL`, then `$EDITOR`, then falls back to `vi`.

### Use `dot-switch paths`

If you're not sure where your files are, run:

```bash
dot-switch paths
```

Output:

```
config:   /home/you/.config/dot-switch/config.toml
state:    /home/you/.local/state/dot-switch/state.json
backups:  /home/you/.local/state/dot-switch/backups
profiles: /home/you/.config/dot-switch/profiles
xdg_cfg:  /home/you/.config
```

### TOML syntax reminder

The manifest and config files use **TOML** format. A few basics:

- `#` starts a comment (everything after it is ignored)
- `key = "value"` sets a text value
- `key = true` or `key = false` sets a boolean
- `key = [ "a", "b" ]` sets a list
- `[[files]]` starts a repeatable table (each `[[files]]` creates one entry in the list)
- Text values must be in quotes: `"hypr/hyprland.conf"` not `hypr/hyprland.conf`

---

*Next: [Safety Features](06-safety.md) — how dot-switch protects your files.*