# PTT Voice Disambiguation + Actionable Tray Items Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Fix PTT routing to the wrong agent when multiple `/ask` calls are pending, by letting the user say the agent name as the first words of their PTT utterance, and optionally pre-select via a clickable tray menu.

**Architecture:** Add `active_agent: Arc<std::sync::Mutex<Option<String>>>` to `AppState`. The tray writes to it on click (pre-selection shortcut). PTT reads it at press time — if set and still pending, uses it directly; otherwise captures all pending as candidates and voice-disambiguates after transcription by extracting the agent name as a prefix of the utterance. Whisper is primed with agent names when multiple are pending.

**Tech Stack:** Rust, axum, tokio, tray-icon 0.19 (muda MenuId), strsim 0.11 (jaro_winkler), whisper-rs.

---

### Task 1: Add `active_agent` to `AppState`

**Files:**
- Modify: `src/lib.rs`

**Step 1: Add the field**

In `src/lib.rs`, add `active_agent` to the `AppState` struct (after `tts_kill`):

```rust
pub active_agent: Arc<std::sync::Mutex<Option<String>>>,
```

**Step 2: Initialize it**

In the `AppState { ... }` constructor block (around line 98), add:

```rust
active_agent: Arc::new(std::sync::Mutex::new(None)),
```

**Step 3: Verify it compiles**

```bash
cargo check 2>&1 | head -20
```
Expected: no errors (only warnings about unused field are fine).

**Step 4: Commit**

```bash
git add src/lib.rs
git commit -m "feat: add active_agent field to AppState for PTT pre-selection"
```

---

### Task 2: Add `pending_count()` to `AskRouter` + regression test

**Files:**
- Modify: `src/router.rs`

**Step 1: Write the failing test first**

Add to the `#[cfg(test)] mod tests` block at the bottom of `src/router.rs`:

```rust
#[test]
fn pending_count_reflects_inserts_and_resolves() {
    let mut router = AskRouter::new();
    assert_eq!(router.pending_count(), 0);

    let (ask1, _rx1) = make_ask(vec![]);
    let (ask2, _rx2) = make_ask(vec![]);
    router.insert("a1".into(), ask1);
    router.insert("a2".into(), ask2);
    assert_eq!(router.pending_count(), 2);

    router.resolve("a1", "done".into());
    assert_eq!(router.pending_count(), 1);
}

#[test]
fn resolve_targets_specific_agent_leaves_other_pending() {
    let mut router = AskRouter::new();
    let (ask1, mut rx1) = make_ask(vec![]);
    let (ask2, mut rx2) = make_ask(vec![]);
    router.insert("a1".into(), ask1);
    router.insert("a2".into(), ask2);

    // Resolve only a1 — a2 must remain pending
    assert!(router.resolve("a1", "yes".into()));
    assert_eq!(router.pending_count(), 1);
    assert!(rx1.try_recv().is_ok());
    assert!(rx2.try_recv().is_err(), "a2 should still be pending");
}
```

**Step 2: Run — expect compile failure (pending_count not defined)**

```bash
cargo test -p callout -- router::tests 2>&1 | tail -10
```
Expected: `error[E0599]: no method named 'pending_count'`

**Step 3: Add `pending_count()` to `AskRouter`**

Add this method after `pending_question` (around line 67 in `src/router.rs`):

```rust
pub fn pending_count(&self) -> usize {
    self.pending.len()
}
```

**Step 4: Run tests — expect pass**

```bash
cargo test -p callout -- router::tests 2>&1 | tail -15
```
Expected: all router tests pass.

**Step 5: Commit**

```bash
git add src/router.rs
git commit -m "feat: add pending_count() to AskRouter + multi-agent regression tests"
```

---

### Task 3: Tray — clickable agent items + `poll()` writes `active_agent`

**Files:**
- Modify: `src/tray.rs`

This is the largest tray change. Do it in one go.

**Step 1: Update `MenuSnapshot` to track `active_agent_id`**

Change the struct (around line 31):

```rust
#[derive(Default, PartialEq)]
struct MenuSnapshot {
    recording: bool,
    rows: Vec<(String, AgentState, Option<String>)>,
    active_agent_id: Option<String>,
}
```

**Step 2: Update `update_menu` to read `active_agent` from state**

In `update_menu` (around line 114), after building `rows`, replace:

```rust
let snapshot = MenuSnapshot { recording, rows };
```

with:

```rust
let active_agent_id = state.active_agent.lock().unwrap().clone();
let snapshot = MenuSnapshot { recording, rows, active_agent_id };
```

Also update `build_menu` call to pass `active_agent_id` — that's handled by the struct automatically since `build_menu` receives the whole snapshot.

**Step 3: Update `build_menu` to make pending-ask agents clickable**

`build_menu` currently takes `(ptt_label, quit_id, snapshot)`. It needs access to agent IDs for clickable menu items. The `rows` Vec is `(name, AgentState, Option<question>)` — it doesn't carry the agent ID. We need to change the snapshot rows to include the agent ID.

Change `MenuSnapshot.rows` type to carry the agent ID:

```rust
#[derive(Default, PartialEq)]
struct MenuSnapshot {
    recording: bool,
    rows: Vec<(String, String, AgentState, Option<String>)>,  // (agent_id, agent_name, state, question)
    active_agent_id: Option<String>,
}
```

Update `update_menu` to populate the new rows format:

```rust
let rows: Vec<(String, String, AgentState, Option<String>)> = agents
    .all()
    .iter()
    .map(|a| {
        let question = router.pending_question(&a.id).map(|q| truncate(q, 30));
        (a.id.clone(), a.name.clone(), a.state.clone(), question)
    })
    .collect();
```

Update `build_menu` loop to use the new tuple shape and make pending agents clickable:

```rust
for (agent_id, name, agent_state, question) in &snapshot.rows {
    let is_active = snapshot.active_agent_id.as_deref() == Some(agent_id.as_str());
    let is_pending = matches!(agent_state, AgentState::Waiting) && question.is_some();

    let prefix = if is_active { "→ " } else { "" };
    let label = match (agent_state, question) {
        (AgentState::Waiting, Some(q)) => format!("{prefix}{name}  ⏳ {q}"),
        (AgentState::Waiting, None)    => format!("{prefix}{name}  ⏳"),
        _                              => format!("{prefix}{name}"),
    };

    if is_pending {
        // Clickable: agent_id encoded in MenuId so poll() can extract it
        menu.append(&MenuItem::with_id(
            MenuId::new(format!("agent:{agent_id}")),
            label,
            true,
            None,
        )).ok();
    } else {
        menu.append(&MenuItem::new(label, false, None)).ok();
    }
}
```

**Step 4: Update `poll()` to accept `Option<&AppState>` and handle agent clicks**

Change the signature and body:

```rust
pub fn poll(tray: &Tray, state: Option<&AppState>) -> bool {
    while let Ok(event) = MenuEvent::receiver().try_recv() {
        if event.id == tray.quit_id {
            return true;
        }
        if let Some(state) = state {
            if let Some(agent_id) = event.id.0.strip_prefix("agent:") {
                *state.active_agent.lock().unwrap() = Some(agent_id.to_string());
                tracing::info!(agent_id = %agent_id, "tray: active agent pre-selected");
            }
        }
    }
    false
}
```

Note: `MenuId` is `pub struct MenuId(pub String)` (from muda 0.15), so `.0` gives the string.

**Step 5: Verify it compiles (main.rs will have a type error on poll — fix next task)**

```bash
cargo check 2>&1 | grep "error\[" | head -10
```
Expected: one error about `poll` call in `main.rs` having wrong argument count — that's expected and fixed in Task 4.

**Step 6: Commit (after Task 4 fixes the compile)**

Wait for Task 4, then commit both together.

---

### Task 4: Update `main.rs` to pass state to `tray::poll()`

**Files:**
- Modify: `src/main.rs` (the `run_macos_main` function, around line 90)

**Step 1: Pass `app_state.as_ref()` to `poll`**

Change:

```rust
if callout::tray::poll(&tray) {
```

to:

```rust
if callout::tray::poll(&tray, app_state.as_ref()) {
```

**Step 2: Verify it compiles cleanly**

```bash
cargo check 2>&1 | grep "error\[" | head -10
```
Expected: no errors.

**Step 3: Commit tasks 3+4 together**

```bash
git add src/tray.rs src/main.rs
git commit -m "feat: make pending-ask tray items clickable to pre-select active agent (#13)"
```

---

### Task 5: PTT voice disambiguation

**Files:**
- Modify: `src/ptt.rs`

This is the core bug fix. All changes are within `src/ptt.rs`.

**Step 1: Replace `pressed_for` variable with two variables**

In `run_loop`, replace:

```rust
let mut pressed_for: Option<String> = None;
```

with:

```rust
let mut pressed_for: Option<String> = None;
let mut disambiguation_candidates: Vec<(String, String)> = Vec::new(); // (agent_id, agent_name)
```

**Step 2: Replace the PTT press target-selection logic**

Replace the block (around lines 75–80):

```rust
pressed_for = state
    .router
    .blocking_lock()
    .pending_agent_ids()
    .next()
    .map(str::to_string);
```

with:

```rust
// Check tray-preselected active agent first
let maybe_active = state.active_agent.lock().unwrap().clone();
let router = state.router.blocking_lock();
let agents = state.agents.blocking_read();

let validated_active = maybe_active.filter(|id| router.pending_question(id).is_some());
if validated_active.is_none() {
    // Stale or unset — clear it
    *state.active_agent.lock().unwrap() = None;
}

if let Some(id) = validated_active {
    pressed_for = Some(id);
    disambiguation_candidates = Vec::new();
} else {
    pressed_for = None;
    disambiguation_candidates = router
        .pending_agent_ids()
        .map(|id| (id.to_string(), agents.name(id)))
        .collect();
}
drop(router);
drop(agents);
```

Note: `agents.name(id)` is defined in `src/agents.rs` and returns `String`.

**Step 3: Pass candidates to `handle_audio`**

In the `HotKeyState::Released` arm (around line 104), change:

```rust
handle_audio(&state, &transcriber, audio, target);
```

to:

```rust
handle_audio(&state, &transcriber, audio, target, disambiguation_candidates.clone());
```

Also reset candidates on release:
```rust
disambiguation_candidates = Vec::new();
```

Full released block:

```rust
HotKeyState::Released if recorder.is_recording() => {
    state.recording.store(false, Ordering::Relaxed);
    let audio = recorder.stop();
    let target = pressed_for.take();
    let candidates = std::mem::take(&mut disambiguation_candidates);
    if audio.len() < MIN_SAMPLES {
        tracing::warn!("PTT release: too short, ignoring");
    } else {
        handle_audio(&state, &transcriber, audio, target, candidates);
    }
}
```

**Step 4: Update `handle_audio` signature and body**

Change the function signature:

```rust
fn handle_audio(
    state: &AppState,
    transcriber: &Transcriber,
    audio: Vec<f32>,
    target_id: Option<String>,
    candidates: Vec<(String, String)>,
)
```

Replace the Whisper prompt section:

```rust
let initial_prompt = if let Some(id) = target_id.as_deref() {
    let terms = state.agents.blocking_read().context_terms(id);
    state.glossary.whisper_prompt(&terms)
} else if !candidates.is_empty() {
    // Prime Whisper with agent names so they transcribe accurately
    candidates.iter().map(|(_, n)| n.as_str()).collect::<Vec<_>>().join(", ")
} else {
    String::new()
};
```

Replace the routing block at the bottom of `handle_audio` (currently around lines 150–159):

```rust
let mut router = state.router.blocking_lock();

let (final_target, answer) = if let Some(id) = target_id {
    // Definite target (single pending or tray pre-selected)
    (id, corrected)
} else if candidates.len() == 1 {
    (candidates.into_iter().next().unwrap().0, corrected)
} else if !candidates.is_empty() {
    // Voice disambiguation: "AgentName answer text"
    match extract_agent_prefix(&corrected, &candidates) {
        Some((id, ans)) if !ans.is_empty() => (id, ans),
        Some((id, _)) => {
            // User said just the agent name — confirm and wait for next press
            let name = candidates.iter().find(|(cid, _)| *cid == id)
                .map(|(_, n)| n.as_str()).unwrap_or("agent");
            drop(router);
            *state.active_agent.lock().unwrap() = Some(id);
            let _ = state.tts_tx.blocking_send(
                format!("Answering {}. Hold to reply.", name)
            );
            return;
        }
        None => {
            let names: Vec<&str> = candidates.iter().map(|(_, n)| n.as_str()).collect();
            drop(router);
            let _ = state.tts_tx.blocking_send(
                format!("Say the agent name first: {}", names.join(" or "))
            );
            return;
        }
    }
} else {
    tracing::info!(transcript = %corrected, "PTT: no pending ask at press time, discarding");
    return;
};

if router.resolve(&final_target, answer.clone()) {
    // Consumed — clear any active_agent pre-selection
    drop(router);
    *state.active_agent.lock().unwrap() = None;
    tracing::info!(agent_id = %final_target, answer = %answer, "ask resolved via PTT");
} else {
    tracing::info!(agent_id = %final_target, "PTT: ask already resolved or timed out");
}
```

**Step 5: Add `extract_agent_prefix` function**

Add this as a private free function at the bottom of `src/ptt.rs`, before `parse_hotkey`:

```rust
/// Extract an agent name prefix from a transcript for voice disambiguation.
/// Tries exact prefix match (longest name first), then fuzzy Jaro-Winkler.
/// Returns `(agent_id, remainder_answer)` if a match is found.
fn extract_agent_prefix(transcript: &str, candidates: &[(String, String)]) -> Option<(String, String)> {
    let t = transcript.trim().to_lowercase();

    // Sort longest name first to avoid "cursor" shadowing "cursor agent"
    let mut sorted: Vec<&(String, String)> = candidates.iter().collect();
    sorted.sort_by(|a, b| b.1.len().cmp(&a.1.len()));

    // Exact prefix match
    for (id, name) in &sorted {
        let n = name.to_lowercase();
        if let Some(rest) = t.strip_prefix(n.as_str()) {
            let answer = rest.trim_start_matches(|c: char| c == ':' || c == ',' || c.is_whitespace());
            return Some((id.clone(), answer.to_string()));
        }
    }

    // Fuzzy: compare word-count-aligned prefix of transcript against agent name
    for (id, name) in &sorted {
        let n = name.to_lowercase();
        let word_count = n.split_whitespace().count();
        let t_prefix: String = t.split_whitespace().take(word_count).collect::<Vec<_>>().join(" ");
        if strsim::jaro_winkler(&t_prefix, &n) > 0.85 {
            let answer: String = t.split_whitespace().skip(word_count).collect::<Vec<_>>().join(" ");
            let answer = answer.trim_start_matches(|c: char| c == ':' || c == ',').trim().to_string();
            return Some((id.clone(), answer));
        }
    }

    None
}
```

**Step 6: Verify it compiles**

```bash
cargo check 2>&1 | grep "error\[" | head -20
```
Expected: no errors.

**Step 7: Run all tests**

```bash
cargo test 2>&1 | tail -20
```
Expected: all pass.

**Step 8: Commit**

```bash
git add src/ptt.rs
git commit -m "fix: voice-disambiguate PTT target when multiple agents have pending asks (#10)"
```

---

### Task 6: Final check + tests

**Step 1: Run full check suite**

```bash
make check
```
Expected: fmt clean, clippy clean, all tests pass.

If clippy complains about unused `candidates` variable on the `pressed_for = None` + zero-pending path, that's fine — the Vec is empty and `mem::take` clears it on release.

**Step 2: Run integration tests specifically**

```bash
cargo test --test api 2>&1 | tail -20
```
Expected: all pass.

**Step 3: Commit if anything was fixed**

If clippy required changes:
```bash
git add -p
git commit -m "chore: fix clippy warnings in PTT disambiguation"
```

---

### How it works end-to-end

**Single pending ask (unchanged):** PTT press → `candidates = [(id, name)]` → transcribe → route directly. No change from current behavior.

**Two+ pending asks:**
- Option A (voice): Hold PTT → say "Claude Code yes" → transcribe → `extract_agent_prefix` matches "Claude Code" → routes "yes" to Claude Code.
- Option B (just the name): Say "Claude Code" → answer is empty → TTS confirms "Answering Claude Code. Hold to reply." → sets `active_agent` → next PTT press goes directly to Claude Code.
- Option C (tray pre-select): Click "Claude Code ⏳ …" in tray → `active_agent = Some("abc123")` → next PTT press routes directly, no name needed.
- No match: TTS says "Say the agent name first: Claude Code or Cursor."

**Regression test coverage:** `resolve_targets_specific_agent_leaves_other_pending` in `src/router.rs` verifies the routing correctness at the router level.
