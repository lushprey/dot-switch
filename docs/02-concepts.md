# dot-switch — Core Concepts

This page explains the key ideas behind dot-switch in plain language. No programming knowledge required.

---

## 1. Profile

A **profile** is a named collection of configuration files. For example:

- `"dark"` — your dark theme settings for Hyprland and Quickshell
- `"light"` — your light theme settings
- `"laptop"` — settings optimized for a small screen

Each profile lives in its own folder inside a central **profiles repository** (by default `~/.config/dot-switch/profiles/`).

Inside a profile folder you'll find:
- The actual config files (e.g. `hypr/hyprland.conf`, `quickshell/config.qml`)
- A manifest file called `dot-switch.toml` that describes what the profile contains

---

## 2. Manifest (`dot-switch.toml`)

The **manifest** is a small text file inside each profile folder. It tells dot-switch:

- What the profile is called (`name`)
- A human-readable description (`description`)
- Which files the profile owns and where they should be symlinked (`[[files]]` entries)

### Example manifest

```toml
name = "dark"
description = "Dark theme for Hyprland and Quickshell"

[[files]]
source = "hypr/hyprland.conf"
target = "hypr/hyprland.conf"

[[files]]
source = "quickshell/config.qml"
target = "quickshell/config.qml"
```

### What `source` and `target` mean

- **`source`** — The path to the file *inside the profile folder*. This is the real file that dot-switch keeps safe in your profiles repo.
- **`target`** — Where the symlink should appear inside your `~/.config/` folder. For example, `target = "hypr/hyprland.conf"` means `~/.config/hypr/hyprland.conf`.

Both paths must be **relative** (no leading `/`) and cannot use `..` to escape their allowed folders. This is a safety feature.

---

## 3. Symlinks

A **symlink** (short for "symbolic link") is like a shortcut file. When a program opens a symlink, it automatically reads the file the symlink points to.

dot-switch works by creating symlinks like this:

```
~/.config/hypr/hyprland.conf  ──►  ~/.config/dot-switch/profiles/dark/hypr/hyprland.conf
```

The "live" file in `~/.config/` is just a pointer. The real file lives safely in your profiles repo. This means:

- You never have two copies of the same config out of sync
- Switching profiles is instant — just repoint the symlinks
- Your programs don't know anything special is happening; they just read the file normally

---

## 4. XDG paths

dot-switch follows the **XDG Base Directory Specification**, a standard for where programs store config and data on Linux/Unix systems. Here are the paths dot-switch uses:

| Purpose | Default path | What it's for |
|---|---|---|
| Tool config | `~/.config/dot-switch/config.toml` | Global settings (reload presets, backup retention, etc.) |
| Profiles repo | `~/.config/dot-switch/profiles/` | Your saved profiles |
| State file | `~/.local/state/dot-switch/state.json` | Remembers current profile + history |
| Backups | `~/.local/state/dot-switch/backups/` | Copies of files before they get replaced |
| Log file | `~/.local/state/dot-switch/dot-switch.log` | Internal debug logs |

> **Note:** `~/.config` is the usual value of `$XDG_CONFIG_HOME`. `~/.local/state` is the usual value of `$XDG_STATE_HOME`. If you set those environment variables, dot-switch respects them.

Run `dot-switch paths` to see exactly where everything lives on your computer.

---

## 5. Config file (`config.toml`)

This is dot-switch's own settings file (not a profile). It lives at `~/.config/dot-switch/config.toml` and controls:

- **`profiles_repo`** — Where your profiles are stored
- **`default_backup_keep_days`** — How many days to keep old backups before deleting them (`0` = never delete)
- **`presets`** — Optional "reload" rules for specific programs (see below)

### Reload presets

Some programs (like Hyprland) watch their config files and reload automatically when they change. Others need to be told to reload. A **preset** is a rule that says:

- Which program this applies to (e.g. `hyprland`, `waybar`)
- Whether it's enabled (`enabled = true/false`)
- What command to run to reload it (`reload_cmd`)
- Which file changes should trigger the reload (`reload_on_files`)

Presets are **disabled by default** because many modern desktop setups already auto-reload. You only need to enable them if your setup doesn't auto-reload.

Example:

```toml
[presets.waybar]
enabled = true
reload_cmd = "pkill -SIGUSR2 waybar"
reload_on_files = ["waybar/config", "waybar/style.css"]
```

This means: when you switch to a profile that changes `waybar/config` or `waybar/style.css`, dot-switch will run `pkill -SIGUSR2 waybar` to tell Waybar to reload.

---

## 6. State file (`state.json`)

dot-switch remembers what you've done in a JSON file called `state.json`. It stores:

- **`current`** — The name of the currently active profile (if any)
- **`history`** — A list of previously active profiles, newest first (up to 20 entries)

This powers two features:

- `dot-switch current` — tells you which profile is active
- `dot-switch revert` — switches back to the previous profile (undo)

---

## 7. Backups

Before dot-switch replaces an existing config file with a symlink, it can save a copy of the current file into a timestamped folder under `~/.local/state/dot-switch/backups/`. This is a safety net.

- Use `--backup` with `dot-switch use` to back up before a switch
- `dot-switch snapshot <paths>` takes a manual backup without switching
- Old backups are automatically pruned after `default_backup_keep_days` (set in `config.toml`)

---

## 8. The "dry run" concept

A **dry run** means "show me what would happen without actually changing anything." dot-switch offers this with:

- `dot-switch diff <profile>` — preview what switching to a profile would change
- `dot-switch use <profile> --dry-run` — preview a switch without writing
- `dot-switch apply --dry-run` — preview applying all profiles

The TUI (interactive menu) always runs a diff preview before you switch.

---

*Next: [Quick Start](03-quickstart.md) — a hands-on tutorial to create your first profile.*