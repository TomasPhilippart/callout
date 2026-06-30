# Dispatch console redesign — design doc

## Why

The current `docs/index.html` is a clean, well-built Apple-style SaaS landing page (white/black, SF Pro, blue accent, rounded pills, glassy nav, floating macOS dropdown mockup). It works, but it could be any dev tool's landing page — nothing about it is specific to what Callout actually is: a push-to-talk voice channel that runs ambient in the background and speaks up when an agent needs you, like a dispatcher.

This redesign leans into that: a dark, CRT/dispatch-console aesthetic grounded in radio dispatch and air-traffic-control transcripts, rather than another generic SaaS template.

## Token system

**Color** (console-only, no light/dark toggle — a dispatch console doesn't have a light mode):
- `--console: #0a0c0a` — background, faint green tint
- `--phosphor: #39ff7a` — active/running state
- `--amber: #ffb000` — waiting/needs-you state
- `--ink: #e8f0e8` — primary text (phosphor afterglow white)
- `--ink-dim: #6b7a6b` — secondary/muted text
- `--line: #1c2420` — hairline borders / panel edges

**Type**: One webfont — JetBrains Mono — used for everything that carries personality: headlines, call-signs, labels, log lines, the install command. Body paragraphs stay in the system sans stack for readability and to avoid a second font load.

**Layout language**: sharp/minimal-radius panels (equipment housing), hairline borders, no rounded pills, no soft drop-shadows, no white card floating in space.

**Signature element**: a live, scroll-independent scrolling channel log in the hero — agent call-signs + timestamps ticking in like a real dispatch transcript, with a blinking cursor — replacing the static macOS dropdown screenshot.

## Section-by-section

1. **Nav** → console header strip with small LED status dots instead of a glassy floating bar. Links: same (How it works, Features, GitHub).
2. **Hero** → headline rewritten in dispatch language (e.g. "ALL CHANNELS. ONE VOICE."). Right side: the live channel-log signature element.
3. **How it works** → kept as a 4-step sequence (it's a genuine process — step markers are earned, not decorative), restyled as channel codes (`CH.01`–`CH.04`) instead of generic numerals.
4. **Features** → 3 "equipment modules": LED indicator + monospace label + body copy, replacing the rounded feature-grid cards.
5. **CTA** → install command framed as typing into a live terminal prompt.
6. **Footer** → a status line, e.g. `SIGNAL: LOCAL · NO CLOUD · OPEN SOURCE`, plus GitHub link.

## Motion

Subtle scanline texture, phosphor glow (box/text-shadow bloom) on active/waiting elements, ticking log lines, blinking cursor. All gated behind `@media (prefers-reduced-motion: reduce)` — same pattern already added to the current page.

## Accessibility floor (non-negotiable regardless of aesthetic)

- All text/background pairs meet WCAG AA contrast (this was a real bug in the previous design — `--dim` text failed at ~2.2:1 — the new palette must be checked against `--console` background before shipping).
- Visible keyboard focus states on nav links, theme-irrelevant now since there's no toggle, but install/copy buttons and GitHub links still need focus rings.
- `prefers-reduced-motion` respected for scanline/glow/ticking animations.
- Responsive down to ~375px width — the channel-log hero panel needs a mobile layout where it stacks below the headline, like the current floating mockup does today.

## Scope

This replaces the existing re-skin work already done in this worktree (contrast fix, reduced-motion, OG tags, robots/sitemap) — those fixes carry forward since they're orthogonal to visual direction. This doc covers the visual/structural rebuild of `docs/index.html` on top of that foundation.
