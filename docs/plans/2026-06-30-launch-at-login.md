# Launch-at-Login Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add `callout install` / `callout uninstall` CLI commands that register callout as a macOS LaunchAgent so it starts automatically at login.

**Architecture:** Write a `~/Library/LaunchAgents/com.callout.plist` pointing at the currently-running binary (`std::env::current_exe()`), then shell out to `launchctl bootstrap` / `launchctl bootout` to load/unload it immediately. No new dependencies — launchctl is always available on macOS. All code is `#[cfg(target_os = "macos")]`-gated.

**Tech Stack:** Rust, clap (already in use), launchctl (macOS system tool), plist XML written as a string.

---

### Task 1: Add `Install` / `Uninstall` to the CLI

**Files:**
- Modify: `src/cli.rs`

**Step 1: Add variants to the `Command` enum**

```rust
/// Register callout as a login item (macOS only)
#[cfg(target_os = "macos")]
Install,
/// Remove callout from login items (macOS only)
#[cfg(target_os = "macos")]
Uninstall,
```

**Step 2: Verify it compiles**

```bash
cargo check 2>&1 | grep "^error" | head -5
```

**Step 3: Commit**

```bash
git add src/cli.rs
git commit -m "feat: add Install/Uninstall variants to CLI Command enum"
```

---

### Task 2: Implement `src/install.rs`

**Files:**
- Create: `src/install.rs`
- Modify: `src/lib.rs` (add `pub mod install;`)

The plist label is `com.callout`. The plist is written to `~/Library/LaunchAgents/com.callout.plist`.

**Step 1: Write the module**

```rust
use std::path::PathBuf;

const LABEL: &str = "com.callout";
const PLIST_FILENAME: &str = "com.callout.plist";

fn plist_path() -> anyhow::Result<PathBuf> {
    let home = std::env::var("HOME")
        .map(PathBuf::from)
        .map_err(|_| anyhow::anyhow!("HOME not set"))?;
    Ok(home.join("Library/LaunchAgents").join(PLIST_FILENAME))
}

fn log_dir() -> anyhow::Result<PathBuf> {
    let home = std::env::var("HOME")
        .map(PathBuf::from)
        .map_err(|_| anyhow::anyhow!("HOME not set"))?;
    Ok(home.join(".callout/logs"))
}

fn plist_contents(binary: &str, stdout: &str, stderr: &str) -> String {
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
    <true/>
    <key>StandardOutPath</key>
    <string>{stdout}</string>
    <key>StandardErrorPath</key>
    <string>{stderr}</string>
</dict>
</plist>
"#
    )
}

fn uid() -> String {
    // SAFETY: getuid() is always safe to call
    unsafe { libc::getuid() }.to_string()
}

pub fn install() -> anyhow::Result<()> {
    let binary = std::env::current_exe()
        .map_err(|e| anyhow::anyhow!("cannot resolve binary path: {e}"))?;
    let binary_str = binary
        .to_str()
        .ok_or_else(|| anyhow::anyhow!("binary path is not valid UTF-8"))?;

    // Warn if the binary looks like a debug/temp build
    if binary_str.contains("/target/debug/") || binary_str.contains("/var/folders/") {
        eprintln!(
            "warning: binary is at {binary_str}\n\
             For a permanent install, run `cargo install --path .` first."
        );
    }

    let plist = plist_path()?;
    if plist.exists() {
        anyhow::bail!(
            "already installed ({}). Run `callout uninstall` first.",
            plist.display()
        );
    }

    let log_dir = log_dir()?;
    std::fs::create_dir_all(&log_dir)?;
    let stdout = log_dir.join("stdout.log");
    let stderr = log_dir.join("stderr.log");

    let contents = plist_contents(
        binary_str,
        stdout.to_str().unwrap(),
        stderr.to_str().unwrap(),
    );

    std::fs::write(&plist, &contents)?;
    println!("wrote {}", plist.display());

    // Load immediately: launchctl bootstrap gui/<uid> <plist>
    let status = std::process::Command::new("launchctl")
        .args(["bootstrap", &format!("gui/{}", uid()), plist.to_str().unwrap()])
        .status()?;

    if !status.success() {
        // Remove the plist so the user isn't left in a broken state
        let _ = std::fs::remove_file(&plist);
        anyhow::bail!("launchctl bootstrap failed (exit {})", status);
    }

    println!("callout will now start automatically at login.");
    Ok(())
}

pub fn uninstall() -> anyhow::Result<()> {
    let plist = plist_path()?;

    if !plist.exists() {
        anyhow::bail!("not installed (plist not found at {})", plist.display());
    }

    // Unload: launchctl bootout gui/<uid> <plist>
    let status = std::process::Command::new("launchctl")
        .args(["bootout", &format!("gui/{}", uid()), plist.to_str().unwrap()])
        .status()?;

    if !status.success() {
        // Non-fatal: the service may not be running; still remove the plist
        eprintln!("warning: launchctl bootout exited with status {status} (continuing)");
    }

    std::fs::remove_file(&plist)?;
    println!("callout removed from login items.");
    Ok(())
}
```

**Step 2: Note on `libc`**

Check whether `libc` is already a dependency:
```bash
grep "^libc" /Users/philippart/Developer/callout/Cargo.toml
```

If not present, add to `Cargo.toml`:
```toml
libc = "0.2"
```

If you prefer to avoid `libc`, replace `uid()` with:
```rust
fn uid() -> String {
    std::process::Command::new("id")
        .arg("-u")
        .output()
        .ok()
        .and_then(|o| String::from_utf8(o.stdout).ok())
        .map(|s| s.trim().to_string())
        .unwrap_or_else(|| "501".to_string())
}
```

**Step 3: Add `pub mod install;` to `src/lib.rs`**

Add after the existing `pub mod` declarations (under the `#[cfg(target_os = "macos")]` block for `tray`):

```rust
#[cfg(target_os = "macos")]
pub mod install;
```

**Step 4: Verify compile**

```bash
cargo check 2>&1 | grep "^error" | head -10
```

**Step 5: Commit**

```bash
git add src/install.rs src/lib.rs Cargo.toml Cargo.lock
git commit -m "feat: implement install/uninstall LaunchAgent management"
```

---

### Task 3: Wire up in `src/main.rs`

**Files:**
- Modify: `src/main.rs`

**Step 1: Add match arms**

In the `match cli.command` block in `main()`:

```rust
#[cfg(target_os = "macos")]
Some(Command::Install) => {
    if let Err(e) = callout::install::install() {
        eprintln!("error: {e:#}");
        std::process::exit(1);
    }
}
#[cfg(target_os = "macos")]
Some(Command::Uninstall) => {
    if let Err(e) = callout::install::uninstall() {
        eprintln!("error: {e:#}");
        std::process::exit(1);
    }
}
```

**Step 2: Verify compile**

```bash
cargo check 2>&1 | grep "^error" | head -10
```

**Step 3: Verify CLI help shows the new commands**

```bash
cargo run -- --help 2>&1 | grep -A2 "install\|uninstall"
```

Expected output includes `install` and `uninstall` subcommands.

**Step 4: Commit**

```bash
git add src/main.rs
git commit -m "feat: wire install/uninstall into main dispatch"
```

---

### Task 4: Final check

**Step 1: Run full check suite**

```bash
make check
```

Expected: fmt clean, clippy clean, all tests pass.

**Step 2: Smoke-test the help output**

```bash
cargo run -- install --help
cargo run -- uninstall --help
```

Expected: both print usage with no errors.

**Step 3: Commit any fixes if needed**

```bash
git add -p && git commit -m "chore: clippy/fmt fixes for install commands"
```

---

### Manual test (after merging, with a stable binary)

```bash
# Install from a proper binary (not debug build)
cargo install --path .
callout install
# → "wrote ~/Library/LaunchAgents/com.callout.plist"
# → "callout will now start automatically at login."

# Verify it's running
launchctl list | grep com.callout

# Uninstall
callout uninstall
# → "callout removed from login items."
```

---

### Notes

- **No `libc` preferred**: use the `id -u` shell-out fallback if keeping deps minimal.
- **`KeepAlive: true`**: launchd restarts callout if it crashes. Pairs well with #12 (persistent logging) so you can see why it crashed.
- **stdout/stderr logs at `~/.callout/logs/`**: lays groundwork for #12 without duplicating work.
- **Non-sandboxed**: callout is not in an app bundle so `SMAppService` is not appropriate here. `launchctl bootstrap gui/<uid>` is the correct modern launchctl verb (replaces the deprecated `launchctl load`).
