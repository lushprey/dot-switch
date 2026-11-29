# dot-switch — Quick Start

This is a hands-on tutorial. By the end, you'll have:

1. Initialized dot-switch
2. Created your first profile from your current config files
3. Created a second profile
4. Switched between them

No programming knowledge required — just type the commands into your terminal.

---

## Step 0: Make sure you have dot-switch installed

You should have the `dot-switch` command available. If not, see the Installation section of the README.

Check it's working:

```bash
dot-switch --version
```

You should see something like `dot-switch 0.1.0`.

---

## Step 1: Initialize dot-switch

Run:

```bash
dot-switch init
```

This creates:
- `~/.config/dot-switch/config.toml` — the global settings file
- `~/.config/dot-switch/profiles/` — where your profiles will live
- `~/.local/state/dot-switch/` — for state and backups

You'll see output showing exactly where these were created on your system.

---

## Step 2: See your current config files

Before creating a profile, you need to know what config files you want to save. Common examples:

- `~/.config/hypr/hyprland.conf` (Hyprland window manager config)
- `~/.config/quickshell/config.qml` (Quickshell desktop shell config)
- `~/.config/waybar/config` and `~/.config/waybar/style.css` (Waybar status bar)

You can list them:

```bash
ls ~/.config/hypr/
ls ~/.config/quickshell/
```

> If these folders don't exist yet, that's fine — you can create profiles later once you have config files.

---

## Step 3: Create your first profile

Let's say you want to save your current Hyprland and Quickshell config as a profile called `"dark"`:

```bash
dot-switch new dark --from-live hypr/hyprland.conf quickshell/config.qml
```

What this does:
1. Creates a new folder `~/.config/dot-switch/profiles/dark/`
2. Copies `~/.config/hypr/hyprland.conf` into `profiles/dark/hypr/hyprland.conf`
3. Copies `~/.config/quickshell/config.qml` into `profiles/dark/quickshell/config.qml`
4. Writes a manifest file `profiles/dark/dot-switch.toml` describing the profile

You'll see output like:

```
Created profile `dark` at /home/you/.config/dot-switch/profiles/dark
Run `dot-switch use dark` to apply it.
```

You can look at what was created:

```bash
cat ~/.config/dot-switch/profiles/dark/dot-switch.toml
ls -R ~/.config/dot-switch/profiles/dark/
```

---

## Step 4: See what profiles exist

```bash
dot-switch list
```

You should see:

```
 dark
```

(The list will be empty of markers since no profile is active yet.)

---

## Step 5: Preview what switching would do

Before actually switching, preview the changes:

```bash
dot-switch diff dark
```

You'll see something like:

```
profile `dark`: would create 2, would replace 0, already linked 0
  + hypr/hyprland.conf -> hypr/hyprland.conf
  + quickshell/config.qml -> quickshell/config.qml
```

The `+` means these symlinks would be created. `~` would mean a file would be replaced. `=` means it's already correctly linked (no change needed).

---

## Step 6: Switch to the profile

```bash
dot-switch use dark
```

Output:

```
profile `dark`: created 2, replaced 0, already linked 0
  + hypr/hyprland.conf -> hypr/hyprland.conf
  + quickshell/config.qml -> quickshell/config.qml
```

Your config files are now symlinked to the `"dark"` profile. Hyprland and Quickshell should pick up the new settings (or you may need to reload them, depending on your setup).

---

## Step 7: Check which profile is active

```bash
dot-switch current
```

Output:

```
dark
```

---

## Step 8: Make changes and create a second profile

Now edit your live config files (e.g. change colors in `~/.config/hypr/hyprland.conf`). Then capture them as a new profile:

```bash
dot-switch new light --from-live hypr/hyprland.conf quickshell/config.qml
```

Now you have two profiles:

```bash
dot-switch list
```

Output:

```
 dark
 light
```

---

## Step 9: Switch between profiles

```bash
dot-switch use light
```

Output:

```
profile `light`: created 2, replaced 0, already linked 0
  + hypr/hyprland.conf -> hypr/hyprland.conf
  + quickshell/config.qml -> quickshell/config.qml
```

Switch back:

```bash
dot-switch use dark
```

---

## Step 10: Undo the last switch

If you want to go back to the profile you were using before the current one:

```bash
dot-switch revert
```

This pops the previous profile from your history and switches to it.

---

## Try the interactive TUI

Run dot-switch with no arguments:

```bash
dot-switch
```

This launches a visual menu:
- Type to filter profiles by name
- ↑/↓ to move up and down
- Enter to switch to the selected profile
- q to quit

The right side shows a live preview of what switching would do (a diff).

---

## What you've accomplished

You now know how to:

| Task | Command |
|---|---|
| Initialize dot-switch | `dot-switch init` |
| Create a profile from live files | `dot-switch new <name> --from-live <paths>` |
| List profiles | `dot-switch list` |
| Preview a switch | `dot-switch diff <name>` |
| Switch to a profile | `dot-switch use <name>` |
| See active profile | `dot-switch current` |
| Undo last switch | `dot-switch revert` |
| Open interactive menu | `dot-switch` |

---

*Next: [Command Reference](04-commands.md) — complete details on every command and flag.*