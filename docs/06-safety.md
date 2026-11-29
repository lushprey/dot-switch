# dot-switch — Safety Features

dot-switch is designed to make managing config files safer than doing it by hand. Here are the protections built in, explained in plain language.

---

## 1. Symlink-only — your real files stay safe

dot-switch never moves or deletes your original config files. It works by creating **symlinks** (shortcuts) from `~/.config/` to files stored in your profiles repo.

The only time a real file is touched is when a symlink needs to replace an existing file at the target location. In that case:

- The existing file is **moved into a backup folder**, not deleted
- You can recover it from `~/.local/state/dot-switch/backups/<timestamp>/`

---

## 2. Automatic backups on every switch

dot-switch **automatically creates a backup** on every profile switch (not just with `--backup`). Before applying a new profile, it saves copies of all files that will be changed into a timestamped folder under:
`~/.local/state/dot-switch/backups/YYYYMMDDTHHMMSS/`

The `--backup` flag still exists but now controls whether the backup location is shown in the output.

Old backups are automatically cleaned up after `default_backup_keep_days` (set in `config.toml`, default 7 days). Set it to `0` to never delete backups.

**Important:** dot-switch always keeps **at least one backup** (the most recent). If you only have one backup, it will never be pruned, ensuring you always have a safety net.

You can also take a manual backup without switching:

```bash
dot-switch snapshot hypr/hyprland.conf waybar/config
```

---

## 3. Idempotent switches — no redundant changes

"Idempotent" means doing the same thing twice has the same effect as doing it once.

If you switch to a profile that's already active (or whose symlinks are already correctly in place), dot-switch detects this and skips those files. It reports them as "already linked" (`=`) instead of replacing them unnecessarily.

This means:
- Running `dot-switch use dark` twice in a row is safe — the second time is a no-op
- Switching to a profile that partially overlaps with the current one only changes the files that differ

---

## 4. Path validation — no escaping allowed

dot-switch checks every path in a profile manifest to make sure it can't escape its allowed area:

- **`source`** paths must be relative and inside the profile folder (no `..`, no leading `/`)
- **`target`** paths must be relative and inside `~/.config/` (no `..`, no leading `/`)

This prevents a malicious or buggy manifest from writing files to arbitrary locations on your system (like `/etc/passwd` or other sensitive files).

---

## 5. Refuses to overwrite directories

If a target location already contains a real directory (not a symlink), dot-switch refuses to replace it with a symlink. This prevents accidentally destroying a folder full of files.

---

## 6. Dry-run preview — see before you act

Several commands support `--dry-run`, which shows what would happen without making any changes:

- `dot-switch diff <name>` — always a dry-run
- `dot-switch use <name> --dry-run`
- `dot-switch apply --dry-run`
- `dot-switch revert --dry-run`

The interactive TUI (`dot-switch` with no arguments) always runs a diff preview before you switch.

---

## 7. History ring buffer — undo your last switch

dot-switch remembers the last 20 profiles you've used in `state.json`. If you switch to a profile and don't like the result, you can undo:

```bash
dot-switch revert
```

This switches back to the previous profile. You can keep reverting to walk back through your history (up to 20 steps).

---

## 8. `--only` for targeted changes

If a profile has many files but you only want to switch one of them:

```bash
dot-switch use dark --only hypr/hyprland.conf
```

This limits the switch to just that file, reducing the chance of unintended changes.

---

## 9. Reload presets are opt-in

Reload commands (like `hyprctl reload`) are **disabled by default**. dot-switch only runs them if you explicitly enable a preset in `config.toml`. This prevents unexpected program restarts.

Even when enabled, you can skip reloads with `--no-reload` or force them with `--reload`.

---

## Summary: Safety at a glance

| Feature | Protection |
|---|---|
| Symlink-only | Original files are never deleted, only linked |
| Backups | Old files saved before replacement; auto-pruned |
| Idempotent | Re-applying same profile is a no-op |
| Path validation | Can't escape profile folder or `~/.config/` |
| Refuse directories | Won't overwrite real folders with symlinks |
| Dry-run | Preview changes before making them |
| History | Undo up to 20 previous switches |
| `--only` | Switch individual files only |
| Opt-in reload | Reload commands disabled by default |

---

*Next: [File Structure](07-file-structure.md) — what each source code file does (for when you want to make changes).*