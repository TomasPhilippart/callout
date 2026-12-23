# Persistent File Logging — Design

Implements GitHub issue #12.

## Problem

`tracing_subscriber::fmt()` in `src/lib.rs` writes only to stdout. Once callout
runs as a launchd LaunchAgent (#11), there's no terminal attached, so all log
output is lost — making "why didn't my agent's notification get spoken"
reports impossible to debug after the fact.

## Design

### 1. Logging setup (`src/lib.rs`, `src/config.rs`)

- Add `Config::logs_dir() -> PathBuf` returning `Config::dir().join("logs")`
  (i.e. `~/.callout/logs`), alongside the existing `models_dir()`.
- Replace the single `tracing_subscriber::fmt()` call in `run_inner` with a
  layered subscriber:
  - `fmt::layer()` to stdout (unchanged — visible when run interactively)
  - `fmt::layer()` to a `tracing_appender::rolling::daily(logs_dir, "callout.log")`
    writer, non-blocking, `.with_ansi(false)` (no color codes in the file)
  - Both share the same `EnvFilter` (`callout=info` default)
- The `non_blocking` writer's `WorkerGuard` is held as a local binding in
  `run_inner`, which doesn't return until shutdown — no extra plumbing needed.
- File naming: `tracing-appender`'s convention with prefix `"callout.log"` →
  `callout.log.2026-06-30`, one per day. No auto-pruning (manual cleanup if
  `~/.callout/logs/` grows too large).
- File logging is unconditional and additive — always on, regardless of
  whether a terminal is attached. Simpler than TTY detection.

### 2. install.rs plist changes

- Drop `StandardOutPath` from `plist_contents` — redundant now that tracing's
  file layer captures everything that would have gone to stdout.
- Keep `StandardErrorPath`, repointed to `~/.callout/logs/launchd-stderr.log`
  (renamed from `stderr.log`). This is a safety net for output that bypasses
  `tracing` entirely: Rust panics print straight to stderr, and `main.rs` has
  a couple of `eprintln!` calls in the tokio-thread error path.
- `log_dir()` in `install.rs` continues to create `~/.callout/logs/` via
  `create_dir_all`, refactored to call `Config::logs_dir()` instead of
  reimplementing the path. Drop the `stdout.log` path construction.

Net effect: `~/.callout/logs/` contains `callout.log.<date>` (rotating,
tracing-owned, the primary debugging artifact) and `launchd-stderr.log`
(single file, crash-only, normally empty).

### 3. `callout logs` CLI subcommand

New `Command::Logs { lines: usize }` variant in `cli.rs` (macOS-gated, matching
`Install`/`Uninstall`):

```rust
/// Print the most recent log lines
#[cfg(target_os = "macos")]
Logs {
    /// Number of lines to print
    #[arg(short = 'n', long, default_value = "100")]
    lines: usize,
},
```

New `src/logs.rs` module:
- List `~/.callout/logs/callout.log.*`, pick the lexicographically-largest
  filename (ISO dates sort correctly as strings).
- If no log files exist, print "no logs found — has callout been run yet?"
  rather than erroring.
- Read the file, print the last N lines (default 100, `-n`/`--lines` to
  override). Read whole file into memory and take the tail — daily files are
  small enough that seek-from-end isn't worth the complexity.
- One-shot: prints and exits. No follow/tail -f mode (debugging tool, not a
  live tailer — `tail -f` directly on the file covers that case).

## Files touched

- `src/config.rs` — add `logs_dir()`
- `src/lib.rs` — layered tracing subscriber
- `src/install.rs` — drop stdout redirect, rename stderr path, use `Config::logs_dir()`
- `src/cli.rs` — add `Logs` variant
- `src/logs.rs` — new module
- `src/main.rs` — wire dispatch
- `Cargo.toml` — add `tracing-appender` dependency
