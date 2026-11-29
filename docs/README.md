# dot-switch — Documentation Index

Welcome to the dot-switch documentation. These guides are written for beginners — no programming knowledge required.

---

## Getting started

| Doc | What it covers |
|---|---|
| [01-overview.md](01-overview.md) | What dot-switch is, why it's useful, and the big picture |
| [02-concepts.md](02-concepts.md) | Core ideas: profiles, manifests, symlinks, XDG paths, config, state, backups |
| [03-quickstart.md](03-quickstart.md) | Step-by-step tutorial: init, create a profile, switch between them |
| [04-commands.md](04-commands.md) | Full command reference — every command and flag |
| [05-configuration.md](05-configuration.md) | Deep dive into `config.toml` and profile manifests |

## Using dot-switch safely

| Doc | What it covers |
|---|---|
| [06-safety.md](06-safety.md) | All the safety features: backups, idempotency, path validation, dry-run, history, and more |

## Modifying dot-switch

| Doc | What it covers |
|---|---|
| [07-file-structure.md](07-file-structure.md) | What each source code file does — a map of the codebase |
| [08-making-changes.md](08-making-changes.md) | Beginner-friendly guide to building, testing, and changing the code |

---

## Suggested reading order

If you're brand new:

1. **01-overview.md** — understand what dot-switch is
2. **02-concepts.md** — learn the key terms (profiles, symlinks, manifests)
3. **03-quickstart.md** — follow the hands-on tutorial
4. **04-commands.md** — keep as a reference while you use the tool
5. **05-configuration.md** — learn how to customize behavior
6. **06-safety.md** — understand how your files are protected

If you want to modify the code:

7. **07-file-structure.md** — see where each piece of code lives
8. **08-making-changes.md** — learn how to build, test, and edit

---

## Other files in the repo

- `README.md` — user-facing overview and installation instructions (at the repo root)
- `CHANGELOG.md` — history of changes by version
- `Cargo.toml` — Rust project configuration (dependencies, version, build settings)

---

*dot-switch — Swap `~/.config` files between named profiles via symlinks. Built for Hyprland and Quickshell, generic for everything.*