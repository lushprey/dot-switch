# dot-switch — Making Changes

This guide is for you if you want to modify dot-switch but are new to Rust (or programming in general). It walks through how to build, test, and make common changes.

---

## Prerequisites

You need the Rust toolchain installed. Check with:

```bash
rustc --version
cargo --version
```

If you don't have them, install Rust from [rustup.rs](https://rustup.rs/).

---

## Building and running

### Build the project

From the `dot-switch` folder:

```bash
cargo build
```

This compiles the program. The first build downloads dependencies and can take a few minutes. Later builds are faster.

### Run the program

```bash
# Run directly via cargo
cargo run -- <arguments>

# Example
cargo run -- list
cargo run -- use dark
cargo run --  # launches the TUI
```

### Build a release (optimized) binary

```bash
cargo build --release
```

The binary will be at `target/release/dot-switch`.

---

## Running tests

```bash
cargo test
```

This runs all unit tests and integration tests. If you make changes, run this to make sure you didn't break anything.

---

## Common changes you might want to make

### 1. Add a new CLI flag or command

**File:** `src/cli.rs`

This file uses a library called `clap` to define commands. To add a new flag to an existing command:

1. Find the command struct (e.g. `Use { ... }`)
2. Add a new field with `#[arg(...)]` attributes
3. Handle the new field in `main.rs` where the command is matched

**Example:** Adding a `--force` flag to `use`:

In `cli.rs`, add to the `Use` struct:
```rust
#[arg(long)]
force: bool,
```

In `main.rs`, in `cmd_use()`, destructure the new field:
```rust
Command::Use { name, only, backup, dry_run, no_reload, reload, force } => {
    // use `force` here
}
```

Then pass it through to the switch engine in `switch.rs`.

### 2. Add a new built-in preset

**File:** `src/presets.rs` and `src/config.rs`

The presets (Hyprland, Quickshell) are defined in `presets.rs` as default values that get written to `config.toml` on first `init`.

To add a new preset:

1. In `presets.rs`, add a new entry to the `defaults()` HashMap
2. In `config.rs`, the `Default` implementation calls `presets::defaults()`, so it's picked up automatically

**Example:** Adding a `swaybg` preset:

```rust
// In presets.rs
m.insert(
    "swaybg".into(),
    PresetConfig {
        enabled: false,
        reload_cmd: "pkill -HUP swaybg".into(),
        reload_on_files = vec!["swaybg/*".into()],
    },
);
```

### 3. Change the history length

**File:** `src/state.rs`

The history ring buffer is capped at 20 entries. Find this line:

```rust
const HISTORY_LIMIT: usize = 20;
```

Change `20` to whatever number you want.

### 4. Change where backups are stored or how long they're kept

**Backup location:** `src/config.rs` — `backups_dir()` method
**Retention period:** Set in `config.toml` via `default_backup_keep_days` (no code change needed)
**Pruning logic:** `src/backup.rs` — `prune()` function

### 5. Add a new output symbol or change the summary line

**File:** `src/switch.rs`

The `Outcome` enum defines what can happen to a file:
```rust
pub enum Outcome {
    Created,
    Replaced,
    AlreadyLinked,
    WouldCreate,
    WouldReplace,
}
```

The summary line is built in `SwitchReport::summary_line()`. You can add new outcomes here and update the match arms in `main.rs` and `tui.rs` that print symbols (`+`, `~`, `=`, `?`).

### 6. Change the TUI behavior

**File:** `src/tui.rs`

The interactive menu handles keyboard input in `run_loop()`. To add a new key binding, add a match arm to the `match key.code` block.

The diff preview is refreshed in `refresh_diff()` and drawn in `draw()`.

---

## The codebase at a glance (for navigating)

When you want to make a change, ask yourself: **what part of the process does this touch?**

| If you want to change... | Look in... |
|---|---|
| Command-line flags and arguments | `src/cli.rs` |
| What happens when a command runs | `src/main.rs` |
| The core switching logic | `src/switch.rs` |
| Profile manifest parsing | `src/manifest.rs` |
| Global config (`config.toml`) | `src/config.rs` |
| State file (`state.json`) | `src/state.rs` |
| Backups | `src/backup.rs` |
| Built-in presets | `src/presets.rs` |
| Interactive TUI | `src/tui.rs` |
| Shared utility functions | `src/util.rs` |
| Tests | `tests/switch_integration.rs` |

---

## A simple example: adding a `--quiet` flag

Let's say you want to add a `--quiet` flag that suppresses all output except errors.

**Step 1:** Add the flag to `src/cli.rs`:

```rust
#[derive(Debug, Parser)]
pub struct Cli {
    #[arg(short, long, action = clap::ArgAction::Count, global = true)]
    pub verbose: u8,

    #[arg(short, long, global = true)]
    pub quiet: bool,  // <-- new flag

    #[command(subcommand)]
    pub command: Option<Command>,
}
```

**Step 2:** Use it in `src/main.rs`:

```rust
fn main() -> Result<()> {
    let cli = Cli::parse();
    let quiet = cli.quiet;
    init_logging(cli.verbose > 0 && !quiet);
    // ... rest stays the same
}
```

And in each command function, conditionally print:

```rust
fn cmd_list() -> Result<()> {
    // ...
    if !quiet {
        println!("{} {}", marker, n);
    }
    Ok(())
}
```

This gives you a feel for how changes flow through the code.

---

## Tips for working with Rust code

1. **`Result<T, E>`** — Many functions return `Result`, meaning they can either succeed with a value (`Ok(value)`) or fail with an error (`Err(error)`). The `?` operator propagates errors: `let x = foo()?;` means "if foo fails, return the error immediately."

2. **`&str` vs `String`** — `&str` is a borrowed text slice (cheap, doesn't own the data). `String` is an owned, heap-allocated string. You'll see both used throughout.

3. **`Option<T>`** — Represents a value that might be absent: `Some(value)` or `None`. Used instead of null pointers.

4. **`#[derive(...)]`** — Automatically generates code for common traits like `Debug` (printable), `Clone` (copyable), `Serialize`/`Deserialize` (TOML/JSON conversion).

5. **The compiler is your friend** — Rust's error messages are usually very helpful. If you make a change and `cargo build` or `cargo check` fails, read the error message carefully — it often tells you exactly what to fix.

---

## Before you make changes

1. **Run `cargo test`** first to make sure everything passes before you change anything
2. **Make small changes** — one feature at a time
3. **Run `cargo test` after each change** to catch regressions early
4. **Read the existing code** — the functions are short and well-organized, so you can usually understand what a file does in a few minutes
5. **Use `cargo check`** for fast compilation checks without building the full binary

---

*You now have a complete picture of dot-switch: what it does, how it's configured, how it stays safe, and how to modify it. Happy hacking!*