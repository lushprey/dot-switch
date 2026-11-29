# dot-switch — Overview

## What is dot-switch?

**dot-switch** is a small command-line tool that lets you save different versions of your computer's configuration files and switch between them with a single command.

Think of it like having "profiles" for your settings — just like a web browser lets you switch between different user profiles with different bookmarks and extensions, dot-switch lets you switch between different configurations for programs like Hyprland (a window manager) and Quickshell (a desktop shell).

## The problem it solves

Many people customize their desktop by editing config files in `~/.config/`. But over time, you might want:

- A **dark theme** profile and a **light theme** profile
- A **work** profile and a **personal** profile
- A **laptop** profile (small screen settings) and a **desktop** profile (large monitor settings)

Without dot-switch, switching means manually editing files, copying backups, and hoping you remember what you changed. With dot-switch, you save each setup as a named "profile" and switch between them instantly.

## How it works (the big picture)

1. You keep a central folder of "profiles." Each profile contains copies of config files plus a small manifest file (`dot-switch.toml`) that says which files belong to it and where they should go.
2. When you run `dot-switch use <profile-name>`, the tool creates **symlinks** (shortcuts) from your live `~/.config/` folder to the files in that profile.
3. Your programs read the config files through the symlinks, so they instantly use the new settings.
4. The tool remembers which profile is active, so you can switch back later.

## Who is this for?

This tool was built primarily for **Hyprland** and **Quickshell** users, but it works for any program that stores its config in `~/.config/`. You don't need to use Hyprland or Quickshell to benefit from it.

## Key features at a glance

| Feature | What it means |
|---|---|
| **Profiles** | Save named sets of config files (e.g. "dark", "light", "work") |
| **Symlinks** | Config files are linked, not copied — changes are immediate |
| **Preview** | See what a switch would do before doing it (`diff`) |
| **Safety** | Existing files are backed up before being replaced; history lets you undo |
| **Optional reload** | Can automatically tell programs to reload their config (opt-in) |
| **Interactive TUI** | Run `dot-switch` with no arguments for a visual, fuzzy-searchable menu |
| **Cross-platform** | Works on Linux, macOS, and Windows (symlinks on Windows require developer mode) |

## What dot-switch does NOT do

- It is **not** a dotfiles manager that clones Git repos of configs (though you can keep your profiles repo in Git yourself)
- It does **not** sync configs between different computers
- It does **not** manage system-wide files outside `~/.config/` (by default)

---

*Next: [Core Concepts](02-concepts.md) — learn the key ideas behind profiles, manifests, symlinks, and XDG paths.*