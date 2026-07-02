# Dispatch Console Redesign Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Rebuild `docs/index.html` (the Callout landing page) from the current Apple-style SaaS look into the dispatch-console visual direction validated in `docs/plans/2026-06-30-dispatch-console-redesign-design.md`.

**Architecture:** This is a single static HTML file with inline `<style>` and `<script>` — no build step, no framework, deployed as-is via GitHub Pages from `docs/`. The plan edits that one file in place, section by section, plus adds a self-hosted webfont under `docs/fonts/`. There is no automated test suite for this page (it's markup/CSS/vanilla JS), so each task's "verification" step is a concrete, repeatable check (HTML parses, expected classes/strings present, computed contrast ratio, no `data-theme` remnants) rather than a unit test — run it and confirm the stated expected output before moving to the next task.

**Tech Stack:** Plain HTML/CSS/vanilla JS. Self-hosted JetBrains Mono variable font (OFL-licensed). No external runtime dependencies (the page must not make any third-party network request, matching the "no internet required" / privacy positioning).

**Working directory:** `/Users/philippart/Developer/callout/.worktrees/website-review` (branch `website-review`). Audit fixes (contrast/reduced-motion/OG-tags/robots/sitemap) and the design doc are already committed on this branch — build on top of them, don't redo them.

---

## Pre-flight (already done — verify, don't redo)

The JetBrains Mono variable font and its OFL license have already been fetched into this worktree:

```
docs/fonts/JetBrainsMono-Variable.woff2   (31,340 bytes, woff2)
docs/fonts/OFL.txt                         (SIL Open Font License text)
```

**Step 1: Verify the files are present and untouched**

Run: `ls -la docs/fonts/ && file docs/fonts/JetBrainsMono-Variable.woff2`
Expected:
```
JetBrainsMono-Variable.woff2
OFL.txt
docs/fonts/JetBrainsMono-Variable.woff2: Web Open Font Format (Version 2), TrueType, length 31340, version 1.0
```

If these are missing, re-fetch before starting Task 1:
```bash
mkdir -p docs/fonts
curl -s -o docs/fonts/JetBrainsMono-Variable.woff2 "https://fonts.gstatic.com/s/jetbrainsmono/v24/tDbv2o-flEEny0FZhsfKu5WU4zr3E_BX0PnT8RD8yKwBNntkaToggR7BYRbKPxDcwgknk-4.woff2"
curl -s -o docs/fonts/OFL.txt "https://raw.githubusercontent.com/JetBrains/JetBrainsMono/master/OFL.txt"
```

---

### Task 1: Wire up the self-hosted variable font

**Files:**
- Modify: `docs/index.html` (`<style>` block, top of file)

**Step 1: Add the `@font-face` rule and font-family tokens**

Insert immediately after the `*, *::before, *::after { ... }` reset rule, before `:root`:

```css
@font-face {
  font-family: 'JetBrains Mono';
  font-style: normal;
  font-weight: 100 800;
  font-display: swap;
  src: url('fonts/JetBrainsMono-Variable.woff2') format('woff2');
}
```

Then inside `:root`, add two new tokens alongside the existing color tokens (these survive into Task 2, which will replace the color tokens around them):

```css
  --mono: 'JetBrains Mono', ui-monospace, "SF Mono", Menlo, monospace;
  --sans: -apple-system, BlinkMacSystemFont, "SF Pro Text", sans-serif;
```

**Step 2: Verify the font loads**

Run: `grep -c "@font-face" docs/index.html && grep -c "fonts/JetBrainsMono-Variable.woff2" docs/index.html`
Expected: both commands print `1`.

Open `docs/index.html` directly in a browser (`open docs/index.html`) — text won't look different yet since nothing uses `--mono`/`--sans` until later tasks, but open devtools Network tab and confirm `JetBrainsMono-Variable.woff2` loads with status 200 from a local file (not a network request).

**Step 3: Commit**

```bash
git add docs/index.html
git commit -m "feat(website): self-host JetBrains Mono variable font"
```

---

### Task 2: Replace color tokens, remove the light/dark toggle

**Files:**
- Modify: `docs/index.html` (`:root` block, `[data-theme="dark"]` block, nav markup, `<script>` theme logic)

This is the biggest structural change: the page goes console-only (dark), so the entire `[data-theme="dark"]` override block and the toggle button disappear, and `:root` becomes the only palette.

**Step 1: Replace the `:root` color tokens**

Replace the whole existing `:root { ... }` block (the one currently holding `--bg`, `--surface`, `--border`, `--text`, `--muted`, `--dim`, `--accent`, `--waiting`, `--active`, and all the `--mk-*` mockup tokens) with:

```css
:root {
  --console:   #0a0c0a;
  --panel:     #0e1210;
  --line:      #1c2420;
  --ink:       #e8f0e8;
  --ink-dim:   #6b7a6b;
  --phosphor:  #39ff7a;
  --amber:     #ffb000;
  --mono: 'JetBrains Mono', ui-monospace, "SF Mono", Menlo, monospace;
  --sans: -apple-system, BlinkMacSystemFont, "SF Pro Text", sans-serif;
}
```

**Step 2: Delete the `[data-theme="dark"]` block entirely**

It immediately follows `:root` — delete the whole rule (every `--mk-*`, `--bg`, `--text` etc. override for dark mode). The console palette is now the only palette.

**Step 3: Remove the theme toggle button from nav**

In the `<nav>` markup, delete the entire `<button id="themeToggle" ...>...</button>` element (including both inline `<svg>` icons inside it).

**Step 4: Remove the theme JS**

In `<script>`, delete this whole block:

```js
// Theme
const root = document.documentElement;
function applyTheme(dark) { ... }
const saved = localStorage.getItem('callout-theme');
applyTheme(saved ? saved === 'dark' : window.matchMedia('(prefers-color-scheme: dark)').matches);
document.getElementById('themeToggle').addEventListener('click', () =>
  applyTheme(root.getAttribute('data-theme') !== 'dark'));
```

Keep the `const root = document.documentElement;` declaration only if a later task needs it (the channel-log component in Task 5 does not — drop it here, re-add only if you find you need it).

**Step 5: Global rebase — every old token reference must resolve**

Every CSS rule elsewhere in the file currently references `--bg`, `--surface`, `--border`, `--border-lo`, `--text`, `--muted`, `--dim`, `--accent`, `--waiting`, `--active`, or any `--mk-*` token. Those will be touched rule-by-rule in Tasks 3–9 as each section is rebuilt, but to keep the page from rendering broken (unstyled) in between tasks, do a temporary mechanical pass now with sed-style find/replace as a bridge:

```
--bg        → --console
--surface   → --panel
--border    → --line
--border-lo → --line
--text      → --ink
--muted     → --ink-dim
--dim       → --ink-dim
--accent    → --phosphor
--waiting   → --amber
--active    → --phosphor
```

Any remaining `--mk-*` reference (mockup-specific tokens used only by the macOS dropdown mockup in the hero) can stay broken for now — that whole markup block is replaced wholesale in Task 5.

Run this from the `docs/` directory:

```bash
cd docs
sed -i '' \
  -e 's/var(--bg)/var(--console)/g' \
  -e 's/var(--surface)/var(--panel)/g' \
  -e 's/var(--border-lo)/var(--line)/g' \
  -e 's/var(--border)/var(--line)/g' \
  -e 's/var(--text)/var(--ink)/g' \
  -e 's/var(--muted)/var(--ink-dim)/g' \
  -e 's/var(--dim)/var(--ink-dim)/g' \
  -e 's/var(--accent)/var(--phosphor)/g' \
  -e 's/var(--waiting)/var(--amber)/g' \
  -e 's/var(--active)/var(--phosphor)/g' \
  index.html
cd ..
```

**Step 6: Verify**

Run: `grep -n "data-theme\|themeToggle\|iconSun\|iconMoon" docs/index.html`
Expected: no output (all references removed).

Run: `python3 -c "import html.parser; p=html.parser.HTMLParser(); p.feed(open('docs/index.html').read()); print('parsed ok')"`
Expected: `parsed ok`

Open `docs/index.html` in a browser. Page should render dark, no theme toggle in nav, no console errors about `themeToggle` being null. Visual styling will look rough/transitional (sharp-vs-round mix) until later tasks — that's expected.

**Step 7: Commit**

```bash
git add docs/index.html
git commit -m "feat(website): switch to console-only dark palette, remove theme toggle"
```

---

### Task 3: Base panel primitives + type scale

**Files:**
- Modify: `docs/index.html` (`body` rule, `code` rule, add new `.panel` utility, button/pill rules)

**Step 1: Update `body` to set the base type stack**

```css
body {
  font-family: var(--sans);
  background: var(--console); color: var(--ink);
  line-height: 1.6; -webkit-font-smoothing: antialiased; overflow-x: hidden;
}
```//Remove the `transition: background 0.3s, color 0.3s;` line — that was for the theme-toggle crossfade, which no longer exists.

**Step 2: Add a `.panel` utility class** (replaces the rounded-card-with-shadow look used by `.hero-card`, `.dive-card`, install row, etc. — apply this class progressively as each section is rebuilt in later tasks; defining it now keeps Tasks 4–9 self-contained)

```css
.panel {
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 3px;
}
```

**Step 3: Update `.btn` and `code` to use the mono face and sharp corners**

```css
.btn { font-family: var(--mono); font-size: 0.85rem; font-weight: 500; text-decoration: none; padding: 10px 22px; border-radius: 3px; border: 1px solid var(--line); transition: opacity 0.15s, border-color 0.15s; }
.btn:hover { opacity: 0.85; border-color: var(--phosphor); }
.btn-fill  { background: var(--phosphor); color: var(--console); border-color: var(--phosphor); font-weight: 700; }
.btn-ghost { color: var(--ink); }

code {
  font-family: var(--mono); font-size: 0.8em;
  background: var(--panel); border: 1px solid var(--line); border-radius: 3px; padding: 1px 5px;
}
```

(The old `.btn { border-radius: 980px; }` pill shape and `.btn-fill { background: var(--accent) ... color: #fff; }` are superseded by this — remove the old rules rather than leaving both.)

**Step 4: Verify**

Run: `grep -n "980px" docs/index.html`
Expected: no output (no pill-shaped buttons remain).

Open in browser: buttons should now be sharp-cornered, monospace-labeled, green-on-dark for the filled variant.

**Step 5: Commit**

```bash
git add docs/index.html
git commit -m "feat(website): add console panel/button primitives and type stack"
```

---

### Task 4: Console header strip (nav)

**Files:**
- Modify: `docs/index.html` (`nav` CSS + markup)

**Step 1: Replace nav CSS**

Replace the existing `nav { ... }` rule (the glassy `backdrop-filter` version) with:

```css
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  height: 48px; display: flex; align-items: center; justify-content: space-between;
  padding: 0 3vw;
  background: var(--console);
  border-bottom: 1px solid var(--line);
  opacity: 0; animation: fadeUp 0.5s ease 0.05s forwards;
}
.nav-status { display: flex; gap: 8px; align-items: center; }
.nav-led { width: 6px; height: 6px; border-radius: 50%; background: var(--phosphor); box-shadow: 0 0 6px var(--phosphor); animation: edotpulse 3s ease-in-out infinite; }
.nav-name { font-family: var(--mono); display: flex; align-items: center; gap: 8px; font-size: 0.95rem; font-weight: 700; letter-spacing: 0.5px; }
```

Delete the old `[data-theme="dark"] nav { ... }` rule reference if it survived Task 2 (it shouldn't have — confirm with grep in Step 3).

**Step 2: Update nav markup**

Replace the `<nav>...</nav>` block with:

```html
<nav>
  <a href="#" class="nav-name" style="text-decoration:none;color:inherit;">
    <span class="nav-led"></span>
    CALLOUT
  </a>
  <div class="nav-links">
    <a href="#how">How it works</a>
    <a href="#features">Features</a>
  </div>
  <div class="nav-right">
    <a href="https://github.com/TomasPhilippart/callout" class="nav-gh">GitHub</a>
  </div>
</nav>
```

(Dropped the bird/agent SVG icon in favor of the LED dot — keep `.nav-links a` and `.nav-right` CSS rules as-is, they already reference the now-rebased tokens from Task 2.)

**Step 2b: Flatten `.nav-gh`'s pill shape**

Tasks 2 and 3 left `.nav-gh { border-radius: 980px; ... }` untouched as out-of-scope (correctly, per their own file lists), but the design doc's layout language is explicit: "no rounded pills... throughout." `.nav-gh` is the last `980px` radius anywhere in the stylesheet — flatten it now that nav is in scope:

```css
.nav-gh { font-size: 0.82rem; color: var(--ink); text-decoration: none; border: 1px solid var(--line); border-radius: 3px; padding: 5px 16px; font-family: var(--mono); transition: border-color 0.15s; }
.nav-gh:hover { border-color: var(--phosphor); }
```

**Step 3: Verify**

Run: `grep -n "data-theme\|nav-icon\|980px" docs/index.html`
Expected: no output (this also closes out the `.nav-gh`/`980px` deferral noted by Task 3's reviewers).

Open in browser: nav should be a flat dark bar with a pulsing green dot, monospace "CALLOUT" wordmark, hairline bottom border (no blur).

**Step 4: Commit**

```bash
git add docs/index.html
git commit -m "feat(website): rebuild nav as console header strip"
```

---

### Task 5: Hero — headline + live channel-log signature element

This is the centerpiece of the redesign — read it through fully before editing.

**Files:**
- Modify: `docs/index.html` (`.hero*` CSS, hero markup, demo-loop `<script>`)

**Step 0: Fix `.hero` padding-top to match the new nav height**

Task 4 changed `nav` from `height: 52px` to `height: 48px` but didn't touch `.hero { padding-top: 52px; ... }`, leaving a 4px mismatch under the fixed header (flagged by Task 4's implementer and reviewer, deliberately deferred here since Task 5 already rewrites hero CSS). Change `.hero`'s `padding-top: 52px;` to `padding-top: 48px;`.

**Step 1: Rewrite hero copy and headline CSS**

Update `.hero-headline` font to mono and tighten further:

```css
.hero-headline {
  font-family: var(--mono);
  font-size: clamp(2.4rem, 5vw, 4.6rem);
  font-weight: 700;
  letter-spacing: -1px; line-height: 1.05;
  margin-bottom: 24px;
  opacity: 0; animation: fadeUp 0.75s cubic-bezier(0.16,1,0.3,1) 0.18s forwards;
}
```

Update the headline markup from `One voice.<br>Every agent.` to:

```html
<h1 class="hero-headline">All channels.<br>One voice.</h1>
```

Update `.hero-eyebrow` text from `agent-agnostic · on-device · open source` to `LIVE · ` + the same three terms in caps, set in mono:

```html
<p class="hero-eyebrow"><span class="eyebrow-dot"></span> AGENT-AGNOSTIC &nbsp;·&nbsp; ON-DEVICE &nbsp;·&nbsp; OPEN SOURCE</p>
```
```css
.hero-eyebrow { font-family: var(--mono); ... } /* add to existing rule */
```

**Step 2: Replace the macOS dropdown mockup with the channel-log panel**

Delete the entire `.hero-card` / `.mb-strip` / `.mb-desktop` / `.mb-dropdown` / `.dd-*` markup block inside `.hero-right`. Replace with:

```html
<div class="hero-right">
  <div class="log-panel panel">
    <div class="log-head">
      <span class="log-title">CHANNEL LOG</span>
      <span class="log-live"><span class="nav-led"></span> LIVE</span>
    </div>
    <div class="log-body" id="logBody"></div>
  </div>
</div>
```

```css
.log-panel { width: 100%; max-width: clamp(280px, 36vw, 480px); display: flex; flex-direction: column; height: 360px; }
.log-head { display: flex; justify-content: space-between; align-items: center; padding: 10px 14px; border-bottom: 1px solid var(--line); font-family: var(--mono); font-size: 0.7rem; letter-spacing: 1px; color: var(--ink-dim); flex-shrink: 0; }
.log-live { display: flex; align-items: center; gap: 6px; color: var(--phosphor); }
.log-body { flex: 1; overflow: hidden; padding: 10px 14px; display: flex; flex-direction: column; gap: 6px; font-family: var(--mono); font-size: 0.78rem; }
.log-line { display: flex; gap: 8px; opacity: 0; animation: logIn 0.4s ease forwards; }
.log-line .ts { color: var(--ink-dim); flex-shrink: 0; }
.log-line .who { flex-shrink: 0; font-weight: 700; }
.log-line .who.amber { color: var(--amber); }
.log-line .who.green { color: var(--phosphor); }
.log-cursor { display: inline-block; width: 7px; height: 14px; background: var(--phosphor); animation: blink 1s step-end infinite; }
@keyframes logIn { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: translateY(0); } }
@keyframes blink { 50% { opacity: 0; } }
```

**Step 3: Drive the log with JS**

Remove the old "Demo loop" `<script>` block (the `states` array / `setAgent` function targeting `#ddSub`, `#agent0`, `#agent1` — those elements no longer exist). Replace with:

```js
// Channel log
const LOG_LINES = [
  { who: 'AUTH-REFACTOR', cls: 'amber', text: 'should I delete the generated files?' },
  { who: 'TEST-RUNNER',   cls: 'green', text: 'starting integration tests' },
  { who: 'YOU',           cls: 'green', text: '"keep them"' },
  { who: 'TEST-RUNNER',   cls: 'green', text: 'build finished, 3 tests failed' },
  { who: 'AUTH-REFACTOR', cls: 'green', text: 'continuing refactor' },
  { who: 'DOC-WRITER',    cls: 'amber', text: 'generate API docs from this branch?' },
];
const logBody = document.getElementById('logBody');
let logIdx = 0;
function pushLogLine() {
  const entry = LOG_LINES[logIdx % LOG_LINES.length];
  logIdx++;
  const line = document.createElement('div');
  line.className = 'log-line';
  const time = new Date(0, 0, 0, 0, 0, logIdx * 7).toTimeString().slice(0, 5);
  line.innerHTML = `<span class="ts">${time}</span><span class="who ${entry.cls}">${entry.who}</span><span>${entry.text}</span>`;
  logBody.appendChild(line);
  while (logBody.children.length > 6) logBody.removeChild(logBody.firstChild);
}
for (let i = 0; i < 5; i++) pushLogLine();
const cursor = document.createElement('span');
cursor.className = 'log-cursor';
logBody.appendChild(cursor);
setInterval(() => { cursor.remove(); pushLogLine(); logBody.appendChild(cursor); }, 2800);
```

Note: timestamps use `new Date(0,0,0,0,0,logIdx*7)` (a fixed epoch date with only the seconds field varying) specifically to avoid calling bare `new Date()`/`Date.now()` — this keeps the function pure/deterministic-shaped while still producing plausible-looking incrementing clock times for the log.

**Step 4: Verify**

Run: `grep -n "mb-dropdown\|ddSub\|agent0\|agent1" docs/index.html`
Expected: no output.

Open in browser: hero right side shows a dark panel titled "CHANNEL LOG" with a pulsing "LIVE" indicator, lines ticking in every ~2.8s with a blinking block cursor, oldest lines scrolling off after 6 are visible.

**Step 5: Commit**

```bash
git add docs/index.html
git commit -m "feat(website): replace hero mockup with live channel-log signature element"
```

---

### Task 6: How it works — channel-code steps

**Files:**
- Modify: `docs/index.html` (`.step-num` rule + markup, step visuals)

**Step 1: Restyle step numbers as channel codes**

```css
.step-num { font-family: var(--mono); font-size: 0.75rem; font-weight: 700; color: var(--phosphor); margin-bottom: 8px; letter-spacing: 1px; }
```

Update markup for each of the 4 `.step-num` elements from `01`/`02`/`03`/`04` to `CH.01`/`CH.02`/`CH.03`/`CH.04`.

**Step 2: Restyle the step-visual panels to use `.panel`**

Add the `.panel` class to each `.step-visual` element (`class="step-visual panel"`), and remove the now-redundant `background`/`border` declarations from the `.step-visual` CSS rule itself (keep padding/border-radius/font-size — actually drop the rule's own `border-radius` too since `.panel` sets `3px`):

```css
.step-visual {
  margin-top: 18px; padding: 14px 16px; font-size: 0.78rem;
}
```

**Step 3: Verify**

Run: `grep -n "CH\.0" docs/index.html`
Expected: 4 matches (CH.01 through CH.04).

Open in browser: step numbers read `CH.01`–`CH.04` in green mono, step visual boxes have sharp corners matching the rest of the page.

**Step 4: Commit**

```bash
git add docs/index.html
git commit -m "feat(website): restyle how-it-works steps as channel codes"
```

---

### Task 7: Features — equipment-module panels

**Files:**
- Modify: `docs/index.html` (`.dive-grid`/`.dive-card` CSS, third feature card's mockup markup+CSS)

**Scope note (amendment):** Task 5's cleanup deliberately kept `.dd-dot`/`.dd-info`/`.dd-name`/`.dd-state`/`.dd-tag`/`.dd-action` and left their `--mk-*` references broken because the third feature card ("Know exactly who's asking") still uses a `.mini-dropdown` mockup built from those classes, styled to look like a macOS status-bar dropdown (rounded 11px corners, drop shadow, fake "Settings…/Quit Callout" menu rows). That's exactly the kind of floating-chrome mockup this redesign replaced in the hero (Task 5) — leaving it as-is and just patching its colors would still look like a re-skinned macOS menu, not a console panel. This amendment replaces Steps 3+ below to rebuild that mockup as a small console-style agent list instead of just recoloring it.

**Step 1: Flatten the grid to bordered panels**

Replace `.dive-grid` background/border (the `1px` gap-as-grid-lines trick) with plain gaps between three `.panel`-styled cards:

```css
.dive-grid {
  display: grid; grid-template-columns: repeat(3,1fr);
  grid-template-rows: auto auto;
  gap: 16px; margin-top: 52px;
}
.dive-card {
  grid-row: span 2; display: grid; grid-template-rows: subgrid;
}
.dive-card:hover { border-color: var(--phosphor); }
```

Add the `panel` class to each of the three `.dive-card` elements in markup (`class="dive-card panel reveal"`, etc., preserving existing `reveal d1`/`d2` classes).

**Step 2: Add an LED indicator to each card's `.dive-label`**

```css
.dive-label { font-family: var(--mono); font-size: 0.7rem; color: var(--phosphor); letter-spacing: 1px; margin-bottom: 10px; display: flex; align-items: center; gap: 6px; }
.dive-label::before { content: ''; width: 6px; height: 6px; border-radius: 50%; background: var(--phosphor); box-shadow: 0 0 6px var(--phosphor); }
```

(No markup change needed — `::before` adds the LED automatically to all three.)

**Step 3: Replace the third card's `.mini-dropdown` mockup with a console agent-list panel**

Delete the entire `.mini-dropdown` markup block (the `.mini-dd-top`/`.mini-dd-title`/`.mini-dd-sub`/`.mini-group`/`.mini-group-label` wrapper and the two "Settings…"/"Quit Callout" `.dd-action` rows inside it) and replace with:

```html
<div class="agent-panel panel">
  <div class="agent-panel-head">AGENTS · 3</div>
  <div class="agent-row hi">
    <span class="dd-dot w"></span>
    <div class="dd-info"><div class="dd-name">auth-refactor</div><div class="dd-state w">waiting for response</div></div>
    <span class="dd-tag">ASK</span>
  </div>
  <div class="agent-row">
    <span class="dd-dot a"></span>
    <div class="dd-info"><div class="dd-name">test-runner</div><div class="dd-state">running integration tests</div></div>
  </div>
  <div class="agent-row">
    <span class="dd-dot a"></span>
    <div class="dd-info"><div class="dd-name">doc-writer</div><div class="dd-state">generating API docs</div></div>
  </div>
</div>
```

(Keeps the existing `.dd-dot`/`.dd-info`/`.dd-name`/`.dd-state`/`.dd-tag` classes and their `w`/`a` modifiers verbatim — only the outer chrome and the fake menu rows are gone.)

Replace the `.mini-dropdown`/`.mini-dd-*`/`.mini-group*`/`.mini-row*` CSS block entirely with:

```css
.agent-panel { width: 100%; padding: 4px 0; }
.agent-panel-head { padding: 8px 13px; font-family: var(--mono); font-size: 0.65rem; letter-spacing: 1px; color: var(--ink-dim); border-bottom: 1px solid var(--line); }
.agent-row { display: flex; align-items: center; gap: 8px; padding: 8px 13px; border-bottom: 1px solid var(--line); }
.agent-row:last-child { border-bottom: none; }
.agent-row.hi { background: rgba(255,176,0,0.06); }
```

Update the now-real (no longer `--mk-*`) values for the classes this markup still uses:

```css
.dd-name  { font-size: 0.73rem; font-weight: 500; color: var(--ink); }
.dd-state { font-size: 0.64rem; color: var(--ink-dim); }
.dd-state.w { color: var(--amber); }
.dd-tag { font-size: 0.58rem; font-weight: 600; color: var(--amber); background: rgba(255,176,0,0.12); border-radius: 3px; padding: 1px 5px; }
```

(Drop the `transition` properties from these — they existed for the old theme-toggle crossfade, which is gone. Drop `.dd-action` and `.dd-action:hover` entirely — nothing uses them anymore now the fake menu rows are gone; confirm with grep before deleting.)

**Step 4: Verify**

Run: `grep -n "mini-dropdown\|mini-dd\|mini-group\|mini-row\|dd-action\|mk-" docs/index.html`
Expected: no output (all mini-dropdown remnants and every `--mk-*` reference gone — this was the last consumer of `--mk-*` tokens in the file).

Open in browser: third feature card shows a flat panel titled "AGENTS · 3" with three rows (dot, name, state, and an amber "ASK" tag on the first/highlighted row), sharp corners matching the other two cards, no drop shadow, no rounded macOS-style chrome.

**Step 5: Commit**

```bash
git add docs/index.html
git commit -m "feat(website): restyle feature grid as equipment-module panels"
```

---

### Task 8: CTA — terminal prompt install command

**Files:**
- Modify: `docs/index.html` (`.cta-install` CSS, markup)

**Step 1: Add a prompt prefix**

```css
.cta-install { font-family: var(--mono); }
.cta-install::before { content: '$ '; color: var(--phosphor); padding-left: 16px; user-select: none; }
```

Apply `.panel` class to `.cta-install` in markup (remove its own `background`/`border` declarations from CSS, keep layout/sizing rules).

**Step 2: Verify**

Open in browser: CTA install row now reads `$ curl -fsSL ...` with a green `$` prompt, sharp-cornered panel.

**Step 3: Commit**

```bash
git add docs/index.html
git commit -m "feat(website): style CTA install row as a terminal prompt"
```

---

### Task 9: Footer status line

**Files:**
- Modify: `docs/index.html` (`footer` markup)

**Step 1: Replace footer-name text**

Change the `<span class="footer-name">Callout</span>` content to a status line:

```html
<span class="footer-name">SIGNAL: LOCAL · NO CLOUD · OPEN SOURCE</span>
```

```css
.footer-name { font-family: var(--mono); font-size: 0.74rem; letter-spacing: 0.5px; color: var(--ink-dim); font-weight: 500; }
```

**Step 2: Verify**

Open in browser: footer left side reads `SIGNAL: LOCAL · NO CLOUD · OPEN SOURCE` in dim mono.

**Step 3: Commit**

```bash
git add docs/index.html
git commit -m "feat(website): restyle footer as a status line"
```

---

### Task 10: Scanline + glow motion layer (reduced-motion gated)

**Files:**
- Modify: `docs/index.html` (new CSS near top of stylesheet, `body::after`)

**Step 1: Add a scanline overlay**

```css
body::after {
  content: '';
  position: fixed; inset: 0; pointer-events: none; z-index: 200;
  background: repeating-linear-gradient(
    to bottom,
    rgba(255,255,255,0.012) 0px,
    rgba(255,255,255,0.012) 1px,
    transparent 1px,
    transparent 3px
  );
  mix-blend-mode: overlay;
}
```

**Step 2: Add phosphor glow to active/waiting indicators**

Find every place `--phosphor` or `--amber` is used as a `background` on a small dot (`.eyebrow-dot`, `.nav-led`, `.dive-label::before`, the log `.who.green`/`.who.amber`) and confirm each already has a matching `box-shadow: 0 0 Npx currentColor`-style glow — `.nav-led` and `.dive-label::before` got one in Tasks 4/7. Add the same treatment to `.eyebrow-dot`:

```css
.eyebrow-dot {
  width: 6px; height: 6px; border-radius: 50%; background: var(--phosphor); flex-shrink: 0;
  box-shadow: 0 0 6px var(--phosphor);
  animation: edotpulse 3s ease-in-out infinite;
}
```

**Step 3: Confirm `prefers-reduced-motion` still covers everything**

The `@media (prefers-reduced-motion: reduce)` block added during the earlier audit fix (`animation-duration: 0.01ms !important` etc., applied via the universal selector) already covers every animation added in this plan, since it targets `*`. No new media query needed — just verify:

Run: `grep -n "prefers-reduced-motion" docs/index.html`
Expected: 1 match (the existing block from the prior commit).

**Step 4: Verify**

Open in browser with devtools → Rendering → "Emulate CSS prefers-reduced-motion: reduce" enabled. Confirm the cursor stops blinking, dots stop pulsing, log lines appear without the slide-in transition.

**Step 5: Commit**

```bash
git add docs/index.html
git commit -m "feat(website): add scanline overlay and phosphor glow accents"
```

---

### Task 11: Responsive pass (375px–820px)

**Files:**
- Modify: `docs/index.html` (`@media (max-width: 820px)` block)

**Step 1: Add console-specific overrides to the existing mobile media query**

Inside the existing `@media (max-width: 820px) { ... }` block, add:

```css
  .log-panel { height: 280px; }
  .nav-name { font-size: 0.85rem; }
```

Check whether any rule inside that block still references a token or class removed in earlier tasks (e.g. `.hero-card` — now gone, replaced by `.log-panel`). Search and update:

Run: `grep -n "hero-card\|mb-desktop" docs/index.html`
Expected: no output (if any remain inside the media query, rename to `.log-panel` or delete the now-irrelevant rule).

**Step 1b: Reconcile `.dive-card`/`.dive-grid` mobile overrides (flagged by Task 7's reviewers)**

The `@media (max-width: 820px)` block still has, from before the redesign:
```css
.dive-grid { grid-template-columns: 1fr; gap: 16px; background: transparent; border: none; border-radius: 0; }
.dive-card { border: 1px solid var(--line); border-radius: 12px; overflow: hidden; }
```
Task 7 flattened `.dive-grid`/`.dive-card` to use the shared `.panel` class (`border-radius: 3px`, `border: 1px solid var(--line)`), but didn't touch this mobile block since it was out of that task's scope. Two problems here now: (1) `.dive-grid`'s `background: transparent; border: none; border-radius: 0` are dead no-ops (the desktop base rule no longer sets those properties, so overriding them to their defaults does nothing); (2) `.dive-card`'s `border-radius: 12px` conflicts with `.panel`'s `3px`, producing rounded corners on mobile but sharp corners on desktop — inconsistent with the "sharp equipment-housing corners throughout" design language.

Replace both rules with:
```css
.dive-grid { grid-template-columns: 1fr; gap: 16px; }
```
(Drop the `.dive-card` mobile rule entirely — `.panel`'s `border-radius: 3px`/`border: 1px solid var(--line)` already apply at every viewport width, no mobile override needed.)

Verify: `grep -n "border-radius: 12px" docs/index.html` should return no output.

**Step 2: Verify**

Open in browser devtools, set viewport to 375×667 (iPhone SE) and 820×1180. Confirm: nav wordmark and GitHub link don't overlap, hero stacks headline above the channel-log panel, log panel doesn't overflow horizontally, step/feature panels stack to one column, footer wraps without overlapping text.

**Step 3: Commit**

```bash
git add docs/index.html
git commit -m "fix(website): responsive fixes for console redesign on narrow viewports"
```

---

### Task 14: Restyle hero `.install-row` to match the CTA terminal-prompt treatment

**Why this exists:** Task 8 restyled the CTA section's install-command row (`.cta-install`) as a terminal prompt (`$` prefix, `.panel` sharp corners). Task 8's code-quality reviewer flagged that the hero's install-command row (`.install-row` — the page's *primary* install CTA, seen before the CTA section) was never revisited by any task in this plan, so it still has the old rounded `10px` corners and no `$` prompt — now visually inconsistent with the row that was just redesigned. This task closes that gap. It also applies the lesson learned in Task 8's font-cascade bug (`font-family` on the container leaking into the Copy button via `inherit`) — scope the mono font to the `::before` prompt glyph only, not the row.

**Files:**
- Modify: `docs/index.html` (`.install-row` CSS, hero markup)

**Step 1: Apply the same terminal-prompt treatment as Task 8**

Current `.install-row` rule:
```css
.install-row {
  display: flex; align-items: center;
  background: var(--panel); border: 1px solid var(--line); border-radius: 10px;
  overflow: hidden; transition: border-color 0.15s;
}
```

Replace with:
```css
.install-row {
  display: flex; align-items: center;
  overflow: hidden; transition: border-color 0.15s;
}
.install-row::before { content: '$ '; font-family: var(--mono); color: var(--phosphor); padding-left: 16px; user-select: none; }
```

Add `panel` to the `.install-row` markup element (`class="install-row panel"`), keeping `:focus-within` behavior intact — `.install-row:focus-within { border-color: var(--ink-dim); }` already exists and only sets `border-color`, which still applies fine on top of `.panel`'s border.

**Step 2: Verify**

Run: `grep -n "border-radius: 10px" docs/index.html`
Expected: no output (this was the last `10px` radius left over from the pre-redesign rounded look).

Run: `grep -n "font-family: inherit" docs/index.html` — confirm `.copy-btn`'s `font-family: inherit` rule still exists (it should, untouched), then manually confirm neither `.install-row` nor `.cta-install` sets `font-family` on themselves (only their `::before`) — this is the specific bug Task 8 hit and fixed; don't reintroduce it here.

Open in browser: hero's install row now reads `$ curl -fsSL ...` with the same green `$` prompt and sharp corners as the CTA section's row further down the page — both install rows should now look identical in treatment.

**Step 3: Commit**

```bash
git add docs/index.html
git commit -m "feat(website): style hero install row as a terminal prompt to match CTA"
```

---

### Task 12: Accessibility & contrast verification, final QA

**Files:**
- None modified unless verification finds a problem — if it does, fix in `docs/index.html` and note which token changed.

**Step 1: Verify contrast ratios for the new palette**

Run this script (it implements the standard WCAG relative-luminance formula — no dependencies):

```bash
python3 - <<'EOF'
def luminance(hex_color):
    hex_color = hex_color.lstrip('#')
    r, g, b = (int(hex_color[i:i+2], 16) / 255 for i in (0, 2, 4))
    def lin(c):
        return c / 12.92 if c <= 0.03928 else ((c + 0.055) / 1.055) ** 2.4
    r, g, b = lin(r), lin(g), lin(b)
    return 0.2126 * r + 0.7152 * g + 0.0722 * b

def contrast(c1, c2):
    l1, l2 = luminance(c1), luminance(c2)
    lighter, darker = max(l1, l2), min(l1, l2)
    return (lighter + 0.05) / (darker + 0.05)

bg = '#0a0c0a'   # --console
panel = '#0e1210' # --panel
pairs = {
    '--ink on --console':     ('#e8f0e8', bg),
    '--ink-dim on --console': ('#6b7a6b', bg),
    '--phosphor on --console': ('#39ff7a', bg),
    '--amber on --console':    ('#ffb000', bg),
    '--ink-dim on --panel':    ('#6b7a6b', panel),
}
for name, (fg, bgc) in pairs.items():
    ratio = contrast(fg, bgc)
    status = 'PASS' if ratio >= 4.5 else 'FAIL'
    print(f"{name}: {ratio:.2f}:1 {status}")
EOF
```

Expected: every pair prints `PASS` (≥4.5:1). If `--ink-dim` fails, darken/lighten it (it's currently `#6b7a6b`) until it passes, then propagate the new value to the `:root` block and re-run.

**Step 2: Re-run the HTML parse check**

Run: `python3 -c "import html.parser; p=html.parser.HTMLParser(); p.feed(open('docs/index.html').read()); print('parsed ok')"`
Expected: `parsed ok`

**Step 3: Confirm no leftover light-theme/old-token references anywhere**

Run: `grep -n "var(--bg)\|var(--surface)\|var(--border)\|var(--accent)\|var(--waiting)\|var(--active)\|var(--text)\|var(--muted)\|var(--dim)\|mk-" docs/index.html`
Expected: no output.

**Step 4: Manual smoke test**

Run: `cd docs && python3 -m http.server 8123` then open `http://localhost:8123/` in a browser. Click through: nav links scroll to sections, copy buttons copy the install command, channel log ticks new lines, GitHub links resolve. Resize to mobile width and re-check Task 11's checklist. Stop the server (Ctrl-C) when done.

**Step 5: Commit (only if Step 1 required a token fix)**

```bash
git add docs/index.html
git commit -m "fix(website): adjust console palette for WCAG AA contrast"
```

---

### Task 15: Restore the macOS-dropdown hero mockup, re-skinned in the console palette

**Why this exists:** After using the site for a bit, the user decided the live channel-log panel (Task 5's signature element) reads as thinner/less crafted than the original macOS-dropdown mockup it replaced — a real "screenshot of an app" (title bar, floating window, drop shadow) beats a bare bordered text box. Separately, the channel-log had an actual bug: every line showed `00:00` because the timestamp trick never accumulated a full minute. Rather than patch the channel-log, revert to the original mockup's structure and re-skin it in the current console palette (it previously only worked because of the `--mk-*` light/dark token system, which no longer exists — Task 12 certified zero `--mk-*` references remain, so this restoration must NOT reintroduce that token family; every color resolves directly to the 7 existing console tokens).

This is a deliberate, disclosed exception to two of this project's own conventions: rounded corners (16px outer card, 12px dropdown corner — a macOS window is inherently rounded; sharp equipment-housing corners would defeat the "real app" illusion) and drop shadows (the design doc says "no soft shadows... throughout," but a floating window without a shadow doesn't read as floating). Every other panel on the page keeps the sharp/flat treatment — this is the one deliberate exception, because it's specifically impersonating desktop window chrome.

**Files:**
- Modify: `docs/index.html` (`.hero-right` markup, remove `.log-*` CSS/JS, add back `.hero-card`/`.mb-*`/`.mb-dropdown`/`.dd-top`/`.dd-group`/`.dd-log`/`.dd-action` CSS, restore the demo-loop `<script>`, fix the `@media (max-width: 820px)` mobile override)

**Step 1: Remove the channel-log implementation**

Delete entirely:
- The `.log-panel`/`.log-head`/`.log-live`/`.log-body`/`.log-line`/`.log-line .ts`/`.log-line .who`/`.log-line .who.amber`/`.log-line .who.green`/`.log-cursor` CSS rules and `@keyframes logIn`/`@keyframes blink`.
- The `<div class="log-panel panel">...</div>` markup inside `.hero-right`.
- The "Channel log" `<script>` block (`LOG_LINES`, `pushLogLine`, the `setInterval(...2800)` loop).
- The mobile override `.log-panel { height: 280px; }` inside `@media (max-width: 820px)`.

**Step 2: Add the mockup CSS, re-skinned**

```css
.hero-card {
  width: 100%; max-width: clamp(280px, 36vw, 460px); border-radius: 16px;
  background: var(--panel); overflow: hidden; display: flex; flex-direction: column;
  box-shadow: -4px 8px 32px rgba(0,0,0,0.6);
}

/* macOS mockup */
.mb-strip {
  height: 27px; background: var(--line); border-bottom: 1px solid var(--console);
  display: flex; align-items: center; justify-content: space-between;
  padding: 0 12px; user-select: none; flex-shrink: 0;
}
.mb-left { display: flex; gap: 12px; }
.mb-left span { font-size: 0.69rem; color: var(--ink-dim); }
.mb-left span:first-child { font-weight: 600; color: var(--ink); }
.mb-right { display: flex; gap: 12px; align-items: center; }
.mb-time { font-size: 0.67rem; color: var(--ink-dim); }
.mb-icon {
  display: flex; align-items: center; gap: 4px;
  background: rgba(57,255,122,0.1); border: 1px solid rgba(57,255,122,0.25);
  border-radius: 4px; padding: 2px 7px; font-size: 0.65rem; font-weight: 500; color: var(--phosphor);
}
.mb-pulse { width: 5px; height: 5px; border-radius: 50%; background: var(--amber); flex-shrink: 0; animation: mbpulse 2s ease-in-out infinite; }
@keyframes mbpulse {
  0%,100% { opacity:1; box-shadow: 0 0 0 0 rgba(255,176,0,0.4); }
  50%      { opacity:0.6; box-shadow: 0 0 0 3px rgba(255,176,0,0); }
}
.mb-desktop {
  flex: 1; min-height: 300px; background: var(--console);
  display: flex; justify-content: flex-end; align-items: flex-start;
  position: relative;
}
.mb-desktop::before {
  content: ''; position: absolute; inset: 0; pointer-events: none;
  background: radial-gradient(ellipse at 25% 65%, rgba(57,255,122,0.05) 0%, transparent 60%),
              radial-gradient(ellipse at 80% 20%, rgba(255,176,0,0.04) 0%, transparent 50%);
}
.mb-dropdown {
  width: 248px; z-index: 1; background: var(--panel);
  border-left: 1px solid var(--line); border-bottom: 1px solid var(--line);
  border-bottom-left-radius: 12px; box-shadow: -4px 8px 32px rgba(0,0,0,0.5); overflow: hidden;
}
.dd-top { padding: 9px 13px 8px; border-bottom: 1px solid var(--line); }
.dd-top-title { font-family: var(--mono); font-size: 0.77rem; font-weight: 600; color: var(--ink); }
.dd-top-sub   { font-size: 0.65rem; color: var(--ink-dim); margin-top: 1px; }
.dd-group { padding: 4px 0; border-bottom: 1px solid var(--line); }
.dd-group-label { padding: 5px 13px 3px; font-family: var(--mono); font-size: 0.6rem; text-transform: uppercase; letter-spacing: 0.7px; color: var(--ink-dim); }
.dd-row { display: flex; align-items: center; gap: 8px; padding: 5px 13px; transition: background 0.25s; }
.dd-row.hi { background: rgba(255,176,0,0.06); }
.dd-log { display: flex; gap: 6px; padding: 3px 13px; font-size: 0.65rem; color: var(--ink-dim); }
.dd-log .who { flex-shrink: 0; font-weight: 500; }
.dd-log .who.w { color: var(--amber); }
.dd-action { padding: 5px 13px; font-size: 0.73rem; color: var(--ink-dim); cursor: default; transition: background 0.1s, color 0.3s; }
.dd-action:hover { background: var(--line); color: var(--ink); }
```

**Do NOT redefine** `.dd-dot`/`.dd-dot.w`/`.dd-dot.a`/`.dd-info`/`.dd-name`/`.dd-state`/`.dd-state.w`/`.dd-tag` — these already exist (added back in Task 7 for the Features section's `.agent-panel`, already using the correct console tokens) and the restored dropdown markup reuses them as-is. Adding duplicate rules for these would be a real defect, not just redundant — check with grep before writing anything for these selectors.

**Step 3: Restore the markup**

Replace `.hero-right`'s contents (currently the `.log-panel` block) with:

```html
<div class="hero-right">
  <div class="hero-card">
    <div class="mb-strip">
      <div class="mb-left">
        <span>&#63743;</span><span>File</span><span>Edit</span><span>View</span>
      </div>
      <div class="mb-right">
        <span class="mb-time">Sat 28 Jun &nbsp;11:42</span>
        <div class="mb-icon">
          <svg width="11" height="11" viewBox="0 0 24 24" fill="currentColor"><path d="M9 13C11.21 13 13 11.21 13 9S11.21 5 9 5 5 6.79 5 9 6.79 13 9 13M9 15C6.33 15 1 16.34 1 19V21H17V19C17 16.34 11.67 15 9 15M16.76 5.36L15.35 6.78C16.37 7.5 17 8.67 17 10S16.37 12.5 15.35 13.22L16.76 14.64C18.18 13.61 19 12.05 19 10S18.18 6.39 16.76 5.36M20.07 2L18.66 3.41C20.64 4.92 22 7.31 22 10S20.64 15.08 18.66 16.59L20.07 18C22.47 16.18 24 13.27 24 10S22.47 3.82 20.07 2Z"/></svg>
          <div class="mb-pulse"></div>
        </div>
      </div>
    </div>
    <div class="mb-desktop">
      <div class="mb-dropdown">
        <div class="dd-top">
          <div class="dd-top-title">Callout</div>
          <div class="dd-top-sub" id="ddSub">2 agents · 1 waiting for you</div>
        </div>
        <div class="dd-group">
          <div class="dd-group-label">Agents</div>
          <div class="dd-row hi" id="agent0">
            <div class="dd-dot w"></div>
            <div class="dd-info"><div class="dd-name">auth-refactor</div><div class="dd-state w">waiting for response</div></div>
            <span class="dd-tag">ASK</span>
          </div>
          <div class="dd-row" id="agent1">
            <div class="dd-dot a"></div>
            <div class="dd-info"><div class="dd-name">test-runner</div><div class="dd-state">running integration tests</div></div>
            <span class="dd-tag" style="visibility:hidden">ASK</span>
          </div>
        </div>
        <div class="dd-group">
          <div class="dd-group-label">Recent</div>
          <div class="dd-log"><span class="who w">auth-refactor</span><span>"Should I delete generated files?"</span></div>
          <div class="dd-log"><span class="who">test-runner</span><span>Build finished, 3 tests failed</span></div>
          <div class="dd-log"><span class="who">test-runner</span><span>Starting integration tests</span></div>
        </div>
        <div class="dd-group" style="border-bottom:none">
          <div class="dd-action">Settings&hellip;</div>
          <div class="dd-action">Quit Callout</div>
        </div>
      </div>
    </div>
  </div>
</div>
```

**Step 4: Restore the demo-loop script**

Add back, in place of the deleted channel-log script:

```js
// Demo loop
const states = [
  { sub:'2 agents · 1 waiting for you', a0:{dot:'w',name:'auth-refactor',state:'waiting for response',sc:'w',tag:true,hi:true},   a1:{dot:'a',name:'test-runner',state:'running integration tests',sc:'',tag:false,hi:false} },
  { sub:'2 agents · all running',        a0:{dot:'a',name:'auth-refactor',state:'continuing refactor',sc:'',tag:false,hi:false},  a1:{dot:'a',name:'test-runner',state:'all tests passed',sc:'',tag:false,hi:false} },
  { sub:'2 agents · 1 waiting for you', a0:{dot:'a',name:'auth-refactor',state:'rewriting auth module',sc:'',tag:false,hi:false}, a1:{dot:'w',name:'test-runner',state:'waiting for response',sc:'w',tag:true,hi:true} },
];
function setAgent(el, s) {
  el.className = 'dd-row' + (s.hi ? ' hi' : '');
  el.querySelector('.dd-dot').className = 'dd-dot ' + s.dot;
  el.querySelector('.dd-name').textContent = s.name;
  const st = el.querySelector('.dd-state'); st.textContent = s.state; st.className = 'dd-state' + (s.sc ? ' '+s.sc : '');
  el.querySelector('.dd-tag').style.visibility = s.tag ? 'visible' : 'hidden';
}
let idx = 0;
setInterval(() => {
  idx = (idx + 1) % states.length;
  const s = states[idx];
  document.getElementById('ddSub').textContent = s.sub;
  setAgent(document.getElementById('agent0'), s.a0);
  setAgent(document.getElementById('agent1'), s.a1);
  document.querySelector('.mb-pulse').style.background = (s.a0.dot==='w'||s.a1.dot==='w') ? 'var(--amber)' : 'var(--phosphor)';
}, 4000);
```

Note: this reuses `var(--amber)`/`var(--phosphor)` in place of the old `var(--waiting)`/`var(--active)` tokens, which no longer exist.

**Step 5: Restore the mobile override**

Inside `@media (max-width: 820px)`, replace the removed `.log-panel { height: 280px; }` with the original pair:
```css
.hero-card { max-width: 100%; }
.mb-desktop { min-height: 220px; }
```

**Step 6: Verify**

Run: `grep -n "log-panel\|log-head\|log-body\|log-line\|logIn\|blink\|LOG_LINES\|pushLogLine\|logIdx" docs/index.html` — expected no output (channel-log fully removed).

Run: `grep -n "\.dd-dot \{\|\.dd-info \{\|\.dd-name \{\|\.dd-state \{\|\.dd-tag \{" docs/index.html` — expected exactly one definition of each (confirm no duplicates were introduced by this task; these were already defined by Task 7 and must not be redeclared).

Run: `grep -n "mk-" docs/index.html` — expected no output (the restoration must not reintroduce any `--mk-*` token).

Run: `python3 -c "import html.parser; p=html.parser.HTMLParser(); p.feed(open('docs/index.html').read()); print('parsed ok')"`

Read the diff and reason through it: hero-card should render as a rounded floating window with a menu-strip top bar, a dropdown-style panel showing agent rows and a recent-activity log, cycling through 3 states every 4s via the restored demo loop.

**Step 7: Commit**

```bash
git add docs/index.html
git commit -m "revert(website): restore macOS-dropdown hero mockup, re-skinned for console palette"
```

---

## After this plan

Once all 12 tasks are committed on `website-review`, use superpowers:finishing-a-development-branch to decide how to land it (PR vs. direct merge) — don't merge to `main` without the user reviewing the rendered page first, since this is a full visual redesign, not a mechanical fix.
