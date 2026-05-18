# Accessibility Audit Report — tokenpath/ iter-001

## Overview
- **Scope**: `/Users/tom/Codes/tokenpath/index.html` (single-file app), dev server `http://localhost:8090`.
- **Standard**: WCAG 2.2 Level AA.
- **Methodology**: source read, headless Chromium DOM dump (`--headless=new --dump-dom`), manual ARIA/landmark analysis, computed sRGB contrast ratios (Python). **No real screen-reader run** (no NVDA/JAWS available on this host; VoiceOver not driven); SR behavior is inferred from markup, not verified.
- **Out of scope / unverifiable**: real VoiceOver/NVDA announcement order, focus-ring visibility under user OS themes, forced-colors mode, 200 %/400 % zoom layout.

## Verdict
**PASS-with-exemptions** — no critical blockers; three serious issues must be fixed before claiming WCAG 2.2 AA conformance, plus a cluster of moderate ARIA defects. The defaults are unusually good for a hand-rolled single-file app (SR-only fallback tables for both charts, reduced-motion honored, real `<button>`/`<table>`/`<h1>`/`<h2>`, 16 px+ body text, ink-blue accent at 8.14:1).

## Summary
| Severity | Count |
|----------|-------|
| Critical | 0 |
| Serious  | 3 |
| Moderate | 6 |
| Minor    | 4 |

## Top-3 blockers (fix before iter-002 ships)
1. **Sortable table headers are fake buttons** (4.1.2, 2.1.1) — `<th role="button" tabindex="0">` lacks a native button; Enter/Space handler exists but **no `aria-pressed`/`aria-sort` is updated on the focused header after sort**, and the role conflicts with the implicit `columnheader` role. Replace with `<button>` inside `<th>`.
2. **Broken `aria-labelledby` on result sections** (1.3.1, 4.1.2) — every results `<section aria-labelledby="sec-model|sec-daily|sec-top">` references IDs that **do not exist in the DOM** (verified via DOM dump: zero matches for `id="sec-`). Screen readers fall back to "section" with no name.
3. **Focus-ring contrast on buttons fails 3:1** (1.4.11, 2.4.13) — `.text-btn:focus-visible` removes outline and only changes color to `--text-primary`; there is no visible focus ring on the two action buttons (`Use sample data`, `Clear`) or on the sortable `<th>`s (`th:focus-visible { outline:none; color:var(--accent) }`). Keyboard users lose track of focus.

## Per-criterion findings

### Serious

**S1 — 4.1.2 Name, Role, Value · Sortable headers**
- Location: `renderTopTable()` (lines 1083–1107) → `<th tabindex="0" role="button" aria-sort="…">`.
- Evidence: `<th class="num" scope="col" tabindex="0" role="button" aria-sort="descending">cost…</th>`.
- Problem: putting `role="button"` on a `<th>` overrides the implicit `columnheader` role — SR no longer announces it as a column header. APG pattern for sortable tables uses `<th><button>` and toggles `aria-sort` on the `<th>`, not role on the header.
- Fix: `<th scope="col" aria-sort="…"><button type="button" class="th-btn">cost</button></th>`; move `tabindex`, click, keydown to the inner button; drop `role="button"` on the `<th>`.
- Verification: VoiceOver should announce "cost, column header, sort descending, button".

**S2 — 1.3.1 Info and Relationships · Dangling `aria-labelledby`**
- Location: `render()` lines 1213, 1218, 1223 — `<section aria-labelledby="sec-model">` etc.
- Evidence: DOM dump shows 0 elements with `id="sec-model"`, `id="sec-daily"`, `id="sec-top"`. The stanza `<h2>` elements have no `id`.
- Fix: either give each stanza's `<h2>` the matching id (`<h2 id="sec-model">── Spend by model</h2>`), or drop `aria-labelledby` and add `aria-label="Spend by model"` on the section.

**S3 — 2.4.7 Focus Visible / 1.4.11 Non-text Contrast · Missing focus ring on buttons & table headers**
- Location: `.text-btn:focus-visible` (line 219) sets `outline:none` with only a color change; `table.top-table thead th:focus-visible` (line 349) does the same.
- Evidence: Color change from `--accent` (#2f4a8a) to `--text-primary` (#1a1917) on `--surface` is a 2.07× luminance shift but provides no spatial indicator — fails 2.4.13 Focus Appearance and 1.4.11 (focus indicators need ≥3:1 against adjacent colors).
- Fix: keep the box-shadow focus-ring pattern used on the textarea: `outline: 2px solid var(--accent); outline-offset: 2px; border-radius: 2px;` on all interactive elements, or `box-shadow: 0 0 0 2px var(--accent)`.

### Moderate

**M1 — 1.4.3 Contrast Minimum · `--text-muted` body usage fails 4.5:1**
- Computed: `--text-muted #88857e` on `--surface #fafaf8` = **3.52:1**, on `--surface-elevated` = 3.68:1, on `--surface-sunken` = 3.29:1. AA requires 4.5:1 for normal text.
- Affected nodes (all use `--text-body` or `--text-small`, i.e. < 18 px regular / 14 px bold):
  - `.version` ("v0.1") — 12 px caption, borderline OK as graphical/decorative but read by SR.
  - `.headline .caption` — "this period across 12,481 requests · 2026-05-01 → 2026-05-31 · format: anthropic-csv" — **12 px caption**, this is meaningful body text.
  - `.bar-label-muted` percentages "(44.9 %)" — 12 px chart text.
  - `.axis-tick`, `.hover-readout`, `table thead th` muted header labels — 12–14 px.
- Note: 12 px caption text under WCAG is "normal text" (large-text threshold is 18 pt/24 px or 14 pt/18.66 px bold), so 4.5:1 still applies.
- Fix: darken `--text-muted` to ≥ `#767369` (≈ 4.5:1 on `--surface`) or restrict its use to truly decorative glyphs (the `.dashes` separator). Reserve `--text-secondary #56544f` (7.24:1) for caption text.

**M2 — 1.3.1 / 4.1.2 · Sample/error/truncated banners use ambiguous `role`**
- `aria-live="polite"` on `#status-region` is correct, but the sample banner uses `role="status"` *inside* a polite live region — the announcement may double-fire on some SRs.
- The error banner uses `role="alert"` (assertive) which is right, but it lives inside a `polite` live region — assertive nested in polite is undefined behavior across SRs.
- Fix: make `#status-region` a plain `<div>` and let each child banner own its own role (`role="status"` / `role="alert"`). Or keep `#status-region` and remove inner roles.

**M3 — 1.3.1 · Privacy footer is inside `<main>`**
- `<footer>` nested inside `<main>` has implicit role `generic`, **not** `contentinfo`. The site has no page-level `contentinfo` landmark.
- Fix: move `<footer class="footer">` outside `</main>` so it becomes the page `contentinfo` landmark.

**M4 — 2.4.6 Headings · `<h2>` text starts with decorative "── "**
- Screen readers will announce "dash dash Spend by model" (VoiceOver) or skip the chars (NVDA varies). Decorative dashes belong in `::before` content or as `aria-hidden` spans.
- Fix: `<h2><span aria-hidden="true">── </span>Spend by model</h2>` or render the dashes via CSS pseudo-element.

**M5 — 4.1.2 · `<span aria-label="version">v0.1</span>` is non-interactive**
- `aria-label` on a non-interactive, non-landmark `<span>` is ignored by most SRs (NVDA/JAWS). The label adds nothing; "v0.1" is already meaningful.
- Fix: drop the attribute, or wrap in `<p>`/use `<small>`.

**M6 — 1.4.1 Use of Color · Sort direction marker `▴/▾` is color-only emphasis**
- The `.sort-marker` is colored `--accent` and uses a triangle glyph. The glyph itself conveys direction (good), but combined with `aria-sort` only on the `<th>` (whose role is being overridden — see S1), SR users may not get a consistent signal.
- Fix: once S1 is fixed, this resolves itself.

### Minor

**Mi1 — 2.5.8 Target Size (AA, 24×24 CSS px)**
- `.text-btn` declares `min-height: 44px` ✓ but width is intrinsic to text ("Clear" is ~ 36 px wide). Each button's hit area meets 24 × 24, but **the two buttons sit on the same row separated only by `gap: var(--space-5)` = 24 px**. WCAG 2.2 allows spacing offsets; 24 px gap satisfies the spacing exception, so this passes — flag only for mobile design polish (preferred 44 × 44).
- The sortable `<th>`s are ≥ 44 px tall via `min-height: 44px` on `th`, but `min-height` on a `<th>` is not honored by all engines (table cells); verify with computed style at runtime.

**Mi2 — 1.4.11 Non-text Contrast · `--border-hairline` 1.31:1 on surface**
- Used for the header underline, stanza rule, footer top border, axis gridlines. These are decorative dividers, exempt from 3:1 (1.4.11 applies to "essential" UI parts). PASS but flag for design-system consistency — the table body row separator uses the same `--border-hairline` and is the only visual row separator → arguably borderline-essential.

**Mi3 — Focus ring `box-shadow` on textarea uses `--accent-weak` (alpha 0.16)**
- Computed blended color ≈ #d5dae8 on `#fafaf8` = **1.34:1**. The ring also gets the `border-color: var(--accent)` 1 px change, which alone provides ~ 8:1 on the textarea outer edge → meets 3:1 against the surrounding surface. PASS, but the 3 px halo itself does not. Combined indicator (border + halo) is sufficient.

**Mi4 — Reduced-motion override is heavy-handed**
- `@media (prefers-reduced-motion: reduce) { *, *::before, *::after { transition-duration: 1ms !important; animation-duration: 1ms !important; } }` ✓ correct intent, but the chart bar/area animations also key off the `reduced` JS flag (passed into renderers) which is set once at render time. If a user toggles the OS setting after load, JS-driven animations still run. Acceptable for v1.

## What's genuinely good (preserve these)
1. **SR-only fallback `<table>` for every SVG chart** — both `Spend by model` and `Daily spend` charts ship a hidden data table with the same numbers. This is the single most common a11y miss on hand-rolled charts, and tokenpath nailed it.
2. **`prefers-reduced-motion` respected** at both the CSS layer (`*` transition override) and the JS layer (`reduced` flag short-circuits chart animation).
3. **Real semantic HTML throughout** — `<main>`, `<header>`, `<footer>`, `<h1>`, `<h2>`, `<button type="button">`, `<table><thead><tbody>`, `<textarea>` with `aria-label`. No `<div role="button">` patterns.
4. **SVG charts have `<title>` + `<desc>` + `role="img"` + `aria-labelledby`** to both — the bar chart `<desc>` even enumerates every model/cost/percent. Excellent.
5. **Live region for status** (`<div id="status-region" aria-live="polite">`) means parse-error / sample-loaded banners are announced without focus changes.
6. **Textarea focus ring is real** (1 px accent border + 3 px halo via `box-shadow`) — the only interactive element where focus is genuinely visible.
7. **High-contrast core palette**: `--text-primary` 16.81:1, `--text-secondary` 7.24:1, `--accent` 8.14:1 on surface. Most body text is comfortably in AAA territory.
8. **Buttons declare `min-height: 44px`** — author thought about touch targets explicitly.
9. **Tab order is naturally correct** because semantic order matches visual order (textarea → sample → clear → footer link). No `tabindex` hacks except the sortable headers.
10. **Footer link has `rel="noopener noreferrer"`** — not a11y but defensible default.

## Remediation priority
- **Immediate (before iter-002)**: S1, S2, S3, M1 (text-muted darken).
- **Short-term (iter-002)**: M2 (banner roles), M3 (footer outside main), M4 (hide decorative dashes).
- **Backlog**: M5, M6, Mi1–Mi4, and verify with real VoiceOver pass + axe-core CI hook.

## Honest caveats
- No screen reader was actually driven. The S2 "dangling aria-labelledby" finding is verified by DOM grep, but VoiceOver may silently fall back to the section's first heading — confirmation requires a real SR pass.
- No keyboard recording was made. The S3 focus-ring finding is from CSS inspection; visual confirmation at runtime needed.
- 200 %/400 % zoom and forced-colors mode not tested.
- axe-core / Lighthouse not run (no Node CLI in this audit pass). The findings here are the kind axe typically misses (broken aria-labelledby targets, role override on `<th>`, missing focus ring after `outline:none`).
