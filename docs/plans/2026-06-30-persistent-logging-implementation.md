# Persistent File Logging Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add rolling daily file logging to `~/.callout/logs/`, plus a `callout logs` CLI command to view recent log output, so debugging works once callout runs unattended via launchd (#11) with no terminal attached.

**Architecture:** Layer a `tracing-appender` non-blocking rolling-file writer alongside the existing stdout `fmt` layer in `tracing_subscriber`. Both share one `EnvFilter`. The LaunchAgent plist's `StandardOutPath` redirect (now redundant) is dropped; `StandardErrorPath` is kept and renamed to make clear it's a narrow crash-output safety net, not the primary log.

**Tech Stack:** Rust, `tracing` + `tracing-subscriber` (already in use), new `tracing-appender` dependency, `clap` (already in use).

---

### Task 1: Add `Config::logs_dir()`

**Files:**
- Modify: `src/config.rs`

**Step 1: Add the method**

In `src/config.rs`, in the `impl Config` block, add right after `models_dir()`:

```rust
pub fn logs_dir() -> PathBuf {
    Self::dir().join("logs")
}
```

**Step 2: Verify compile**

```bash
cargo check 2>&1 | grep "^error" | head -5
```
Expected: no errors.

**Step 3: Commit**

```bash
git add src/config.rs
git commit -m "feat: add Config::logs_dir() helper"
```

---

### Task 2: Add `tracing-appender` dependency

**Files:**
- Modify: `Cargo.toml`

**Step 1: Add to `[dependencies]`**

In `Cargo.toml`, add this line right after `tracing-subscriber`:

```toml
tracing-appender = "0.2"
```

**Step 2: Verify it resolves**

```bash
cargo check 2>&1 | tail -20
```
Expected: dependency resolves and downloads cleanly, no errors (may take a moment to fetch).

**Step 3: Commit**

```bash
git add Cargo.toml Cargo.lock
git commit -m "chore: add tracing-appender dependency"
```

---

### Task 3: Layered tracing subscriber in `src/lib.rs`

**Files:**
- Modify: `src/lib.rs`

**Step 1: Replace the subscriber setup**

Current code (lines 56-62 in `run_inner`):

```rust
async fn run_inner(state_tx: Option<std::sync::mpsc::SyncSender<AppState>>) -> anyhow::Result<()> {
    tracing_subscriber::fmt()
        .with_env_filter(
            tracing_subscriber::EnvFilter::try_from_default_env()
                .unwrap_or_else(|_| "callout=info".into()),
        )
        .init();
```

Replace with:

```rust
async fn run_inner(state_tx: Option<std::sync::mpsc::SyncSender<AppState>>) -> anyhow::Result<()> {
    use tracing_subscriber::prelude::*;

    std::fs::create_dir_all(Config::logs_dir()).ok();
    let file_appender = tracing_appender::rolling::daily(Config::logs_dir(), "callout.log");
    let (file_writer, _log_guard) = tracing_appender::non_blocking(file_appender);

    let env_filter = || {
        tracing_subscriber::EnvFilter::try_from_default_env().unwrap_or_else(|_| "callout=info".into())
    };

    tracing_subscriber::registry()
        .with(env_filter())
        .with(tracing_subscriber::fmt::layer())
        .with(
            tracing_subscriber::fmt::layer()
                .with_writer(file_writer)
                .with_ansi(false),
        )
        .init();
```

Notes:
- `_log_guard` (the `WorkerGuard`) must stay alive for the process lifetime — it's a local binding in `run_inner`, which doesn't return until `api::serve(state).await` finishes at shutdown. Don't rename it to `_` (that drops it immediately) — the `_`-prefix is just to silence the "unused variable" warning while still keeping it alive for the binding's scope.
- `env_filter` is a closure (not a single `EnvFilter` value) because `EnvFilter` doesn't implement `Clone`, and we need one instance per `.with()` call... actually wait, check this carefully in Step 2 below.

**Step 2: Verify the env_filter approach compiles — adjust if needed**

`tracing_subscriber::registry().with(filter)` applies the filter to the whole registry (both layers), not per-layer. So actually only ONE `EnvFilter` is needed, applied once via `.with(env_filter())`. Simplify if you find the closure indirection unnecessary — try:

```rust
async fn run_inner(state_tx: Option<std::sync::mpsc::SyncSender<AppState>>) -> anyhow::Result<()> {
    use tracing_subscriber::prelude::*;

    std::fs::create_dir_all(Config::logs_dir()).ok();
    let file_appender = tracing_appender::rolling::daily(Config::logs_dir(), "callout.log");
    let (file_writer, _log_guard) = tracing_appender::non_blocking(file_appender);

    let env_filter = tracing_subscriber::EnvFilter::try_from_default_env()
        .unwrap_or_else(|_| "callout=info".into());

    tracing_subscriber::registry()
        .with(env_filter)
        .with(tracing_subscriber::fmt::layer())
        .with(
            tracing_subscriber::fmt::layer()
                .with_writer(file_writer)
                .with_ansi(false),
        )
        .init();
```

Use whichever compiles — try this simpler version first.

**Step 3: Verify compile**

```bash
cargo check 2>&1 | grep "^error" | head -20
```
Expected: no errors. If there's a type mismatch on `.with()`, check that `use tracing_subscriber::prelude::*;` is present (it brings the `SubscriberExt`/`SubscriberInitExt` traits into scope that provide `.with()`/`.init()` on `registry()`).

**Step 4: Manual smoke test — verify both outputs work**

```bash
cargo build 2>&1 | tail -5
RUST_LOG=callout=info ./target/debug/callout ptt-test
ls -la ~/.callout/logs/
cat ~/.callout/logs/callout.log.* 2>/dev/null | tail -5
```

Note: `ptt-test` doesn't go through `run_inner` (it's a separate code path in `main.rs`), so this won't produce log output. Instead, smoke-test with a brief serve run:

```bash
timeout 3 ./target/debug/callout serve 2>&1 | head -5
ls -la ~/.callout/logs/
cat ~/.callout/logs/callout.log.* 2>/dev/null
```

Expected: stdout shows the usual startup log lines (e.g. "Whisper model not found" or "Whisper model loaded"), AND `~/.callout/logs/callout.log.<today's date>` exists and contains the same lines (without ANSI color codes).

**Step 5: Commit**

```bash
git add src/lib.rs
git commit -m "feat: add rolling daily file logging alongside stdout"
```

---

### Task 4: Update `install.rs` — drop stdout redirect, rename stderr path

**Files:**
- Modify: `src/install.rs`

**Step 1: Replace the private `log_dir()` function**

Current:
```rust
fn log_dir() -> anyhow::Result<PathBuf> {
    Ok(home_dir()?.join(".callout/logs"))
}
```

Replace with (delegates to the shared helper instead of reimplementing the path):
```rust
fn log_dir() -> PathBuf {
    crate::Config::logs_dir()
}
```

Since this no longer returns a `Result`, update call sites accordingly (see Step 2).

**Step 2: Update `plist_contents` signature and call site**

Current `plist_contents`:
```rust
fn plist_contents(binary: &str, stdout: &str, stderr: &str) -> String {
    let binary = xml_escape(binary);
    let stdout = xml_escape(stdout);
    let stderr = xml_escape(stderr);
    format!(
        r#"<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>{LABEL}</string>
    <key>ProgramArguments</key>
    <array>
        <string>{binary}</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <dict>
        <key>SuccessfulExit</key>
        <false/>
    </dict>
    <key>StandardOutPath</key>
    <string>{stdout}</string>
    <key>StandardErrorPath</key>
    <string>{stderr}</string>
</dict>
</plist>
"#
    )
}
```

Replace with (drop `stdout` param and `StandardOutPath` key entirely):
```rust
fn plist_contents(binary: &str, stderr: &str) -> String {
    let binary = xml_escape(binary);
    let stderr = xml_escape(stderr);
    format!(
        r#"<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>{LABEL}</string>
    <key>ProgramArguments</key>
    <array>
        <string>{binary}</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <dict>
        <key>SuccessfulExit</key>
        <false/>
    </dict>
    <key>StandardErrorPath</key>
    <string>{stderr}</string>
</dict>
</plist>
"#
    )
}
```

**Step 3: Update `install()` to match**

Current relevant section:
```rust
    let log_dir = log_dir()?;
    std::fs::create_dir_all(&log_dir)
        .with_context(|| format!("failed to create log directory {}", log_dir.display()))?;
    let stdout = log_dir.join("stdout.log");
    let stderr = log_dir.join("stderr.log");

    let contents = plist_contents(
        binary_str,
        stdout.to_str().unwrap(),
        stderr.to_str().unwrap(),
    );
```

Replace with:
```rust
    let log_dir = log_dir();
    std::fs::create_dir_all(&log_dir)
        .with_context(|| format!("failed to create log directory {}", log_dir.display()))?;
    let stderr = log_dir.join("launchd-stderr.log");

    let contents = plist_contents(binary_str, stderr.to_str().unwrap());
```

**Step 4: Verify compile**

```bash
cargo check 2>&1 | grep "^error" | head -10
```
Expected: no errors. `PathBuf` import may now be only used by `plist_path` — confirm it's still imported (it should be, no changes needed there).

**Step 5: Run existing tests**

```bash
cargo test 2>&1 | tail -15
```
Expected: all pass (no existing tests directly exercise `install.rs`, but confirm nothing else broke).

**Step 6: Commit**

```bash
git add src/install.rs
git commit -m "feat: drop redundant stdout redirect from LaunchAgent plist"
```

---

### Task 5: `callout logs` CLI command

**Files:**
- Modify: `src/cli.rs`
- Create: `src/logs.rs`
- Modify: `src/lib.rs` (register module)
- Modify: `src/main.rs` (wire dispatch)

**Step 1: Add the `Logs` variant to `src/cli.rs`**

In the `Command` enum, add after `Uninstall`:

```rust
/// Print the most recent log lines
#[cfg(target_os = "macos")]
Logs {
    /// Number of lines to print
    #[arg(short = 'n', long, default_value = "100")]
    lines: usize,
},
```

**Step 2: Create `src/logs.rs`**

```rust
use anyhow::Context;
use std::path::PathBuf;

use crate::Config;

/// Find the most recently-rotated log file (tracing-appender's daily files
/// sort lexicographically by date, so the max filename is the newest).
fn latest_log_file() -> anyhow::Result<Option<PathBuf>> {
    let dir = Config::logs_dir();
    if !dir.exists() {
        return Ok(None);
    }

    let mut candidates: Vec<PathBuf> = std::fs::read_dir(&dir)
        .with_context(|| format!("failed to read log directory {}", dir.display()))?
        .filter_map(|entry| entry.ok())
        .map(|entry| entry.path())
        .filter(|path| {
            path.file_name()
                .and_then(|n| n.to_str())
                .is_some_and(|n| n.starts_with("callout.log."))
        })
        .collect();

    candidates.sort();
    Ok(candidates.into_iter().next_back())
}

pub fn print_recent(lines: usize) -> anyhow::Result<()> {
    let Some(path) = latest_log_file()? else {
        println!("no logs found — has callout been run yet?");
        return Ok(());
    };

    let contents = std::fs::read_to_string(&path)
        .with_context(|| format!("failed to read log file {}", path.display()))?;

    let all_lines: Vec<&str> = contents.lines().collect();
    let start = all_lines.len().saturating_sub(lines);

    println!("== {} ==", path.display());
    for line in &all_lines[start..] {
        println!("{line}");
    }

    Ok(())
}
```

**Step 3: Register the module in `src/lib.rs`**

Add near the other `#[cfg(target_os = "macos")]` modules (next to `install`):

```rust
#[cfg(target_os = "macos")]
pub mod logs;
```

**Step 4: Wire dispatch in `src/main.rs`**

Find the match arms for `Install`/`Uninstall` (added in a previous task) and add a sibling arm:

```rust
#[cfg(target_os = "macos")]
Some(Command::Logs { lines }) => callout::logs::print_recent(lines),
```

**Step 5: Verify compile**

```bash
cargo check 2>&1 | grep "^error" | head -20
```
Expected: no errors.

**Step 6: Manual smoke test**

```bash
cargo build 2>&1 | tail -5
./target/debug/callout logs --help
# Produce some log lines first:
timeout 2 ./target/debug/callout serve > /dev/null 2>&1
./target/debug/callout logs
./target/debug/callout logs -n 5
```

Expected:
- `logs --help` shows usage with the `-n`/`--lines` flag
- `logs` (no args) prints up to 100 recent lines from `~/.callout/logs/callout.log.<today>`, prefixed with the `== <path> ==` header
- `logs -n 5` prints only the last 5 lines

Also test the empty case (only safe to do once, before logs exist — if you've already run `serve` above, skip this or test in a scratch `$HOME`):
```bash
HOME=/tmp/callout-empty-test ./target/debug/callout logs
```
Expected: "no logs found — has callout been run yet?"

**Step 7: Commit**

```bash
git add src/cli.rs src/logs.rs src/lib.rs src/main.rs
git commit -m "feat: add 'callout logs' command to view recent log output"
```

---

### Task 6: Final check

**Step 1: Run full check suite**

```bash
make check
```
Expected: fmt clean, clippy clean, all tests pass.

**Step 2: Full manual smoke test**

```bash
cargo run -- --help 2>&1 | grep -A1 "logs\|install\|uninstall"
```
Expected: all three subcommands listed.

**Step 3: Commit any fixes**

```bash
git add -p
git commit -m "chore: fmt/clippy fixes for persistent logging"
```

---

### Notes for the implementer

- `tracing-appender`'s `rolling::daily(dir, prefix)` creates files named `{prefix}.{YYYY-MM-DD}` — e.g. `callout.log.2026-06-30`. Confirm this naming by checking actual output in Task 3 Step 4 rather than assuming — minor version differences in `tracing-appender` could change the separator.
- `std::fs::create_dir_all(Config::logs_dir()).ok()` in `run_inner` silently ignores failure (using `.ok()` not `?`) because logging setup must not prevent the daemon from starting — if the log directory can't be created, stdout logging still works and that's an acceptable degraded mode. This is consistent with the existing pattern of `voices::is_installed` only warning, not failing, on misconfiguration.
- `latest_log_file()` filters by the `callout.log.` prefix specifically, so it won't pick up `launchd-stderr.log` (a different file in the same directory) if that ever exists alongside.
