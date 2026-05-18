# Generator State — Iteration 001

## What Was Built

Single-file `index.html` (~52 KB, ~1500 LOC, no deps, zero network). Implements all 5 features per spec:

1. **Paste input** — textarea (mono, surface-elevated, 2px radius, focus ring), two text buttons (`Use sample data`, `Clear`). Auto-detects CSV vs JSON on input (debounced 120ms).
2. **Total spend headline + per-model bar chart** — display number in mono 48px tabular-nums; hand-rolled SVG horizontal bars (top-4 + "other"), animated 0→width on data load, hover shifts fill to `--text-primary`, hover readout in top-right, SR-only fallback table.
3. **Daily area chart** — hand-rolled SVG with area (chart-1 @ 0.18 opacity) + line (1.5px), hairline gridlines, mono axis ticks, `clip-path` reveal animation, single-point degenerate case → dot, 56+ days → monthly thinning.
4. **Top-10 table** — sortable headers (click + keyboard Enter/Space), Unicode `▴ ▾` markers, hairline rows, hover left-border accent (2px), columns adapt per granularity (per-request vs per-day).
5. **Empty state + sample data + banner** — sample preloaded on first render, banner above results, dismisses when user pastes own data.

Privacy footer always visible: 4 `// comment` lines (first weight 500), one real link to github.com/tom/tokenpath.

`?selftest=1` runs **34 assertions** (well above the 20 minimum) covering parsers, aggregators, edge cases, DOM presence, anti-slop greps (gradients, shadow count, font count, SVG title/desc). Title is set to `selftest: N/N pass`; results render as a stanza appended at the bottom.

## Design Token Compliance

- All colors via CSS custom properties on `:root` — every hex value matches DESIGN.md §2 verbatim.
- All spacing snaps to the 8-token scale (0, 4, 8, 12, 16, 24, 32, 48, 80).
- Two font families only (`--font-sans`, `--font-mono`), three weights (400, 500, 600).
- Single `box-shadow` declaration (the textarea focus ring). Link focus uses `outline` instead.
- Border-radius capped at 2px.

## Anti-Slop Sweep — all 15 bans clean

Verified via `grep -aciE` (treating file as text since unicode arrow trips `file` detection):

| Ban | Count |
|---|---|
| linear-gradient / radial-gradient / conic-gradient | 0 |
| backdrop-filter | 0 |
| prefers-color-scheme / data-theme (dark toggle) | 0 |
| lucide / heroicon / phosphor / feather / fontawesome / material-icons | 0 |
| `box-shadow:` declarations | 1 (focus ring only) |
| border-radius > 4px | 0 |
| #3b82f6 / #60a5fa (SaaS-blue) | 0 |
| "get started for free" / "trusted by" / "loved by developers" | 0 |
| skeleton / shimmer | 0 |
| countup / count-up / odometer | 0 |
| intercom / crisp / drift / hotjar / chatwoot | 0 |
| cookie banner / gdpr | 0 |
| "powered by" / "made with claude" / "built with" | 0 |
| third font stack | none — two families only |
| emoji in body chrome | none — only U+2190 LEFTWARDS ARROW (allowed) and U+25BE/U+25B4 sort glyphs |

## Honest Imperfections (do not hide)

1. **Sample data fidelity vs. real Anthropic CSVs.** The shape is the v1 spec assumption (date, model, input_tokens, output_tokens, cost_usd). Per spec §4.4 and §9 open-risk #1: if real exports differ, v1.1 corrects.
2. **System fonts only.** Inter and JetBrains Mono are *referenced* but no woff2 is shipped. The fallback stack (system mono / system sans) is what most users will actually see. This is on-strategy per spec §4.7 trade-off ("zero-CDN compliance > brand consistency"), but the brand-fidelity cost is real.
3. **Per-day "requests" column for Anthropic CSV.** Since CSV is per-request in v1, each row counts as 1 request. If a real Anthropic CSV is aggregated per (date, model) with a row-level `n_requests`, the count will be wrong. Selftest does not catch this — covered by NormalizedRow contract instead.
4. **Bar chart "hover readout" is minimal.** A single `<text>` element in the top-right shows `model · $amount` on hover. No tooltip box, per design. Some users may not notice this micro-interaction.
5. **Daily-chart x-axis thinning is coarse.** With 31 days it shows `[first, mid, last]` only. >56 days drops to monthly. Some date ranges may feel under-labeled. Trade-off: keeping axis breathing room.
6. **`view source` is plain text, not a link.** `view-source:` URI scheme is blocked from anchor hrefs in all major browsers; rather than ship a broken link, the footer instructs the user with the keyboard shortcut. Privacy commitment "View source" still satisfied via the github.com link directly above it.
7. **Sample CSV is generated client-side (~12,481 rows) at preload.** Adds ~10–30ms parse cost on first load. Synchronous, fits well within the 250ms TTI budget on a modern machine.
8. **CSV parser does not handle quoted commas inside cells.** Anthropic's documented export doesn't need it, but a defensive fix is on the table for iter-002.
9. **No actual mobile testing yet.** Layout uses single column + `--space-5` page margin under 640px, table has `overflow-x: auto`. Spot-check only via DevTools viewport in iter-001.
10. **Repository wordmark link `github.com/tom/tokenpath` is a placeholder owner**, since the real repo path was not provided. Will be swapped to the real path when known.

## Dev Server

- URL: http://localhost:8090
- Status: running (Python http.server, pid in `lsof -iTCP:8090`)
- Command to restart: `cd /Users/tom/Codes/tokenpath && python3 -m http.server 8090`
- Selftest URL: http://localhost:8090/index.html?selftest=1

## Files Changed

- `index.html` — created (single file, 52 KB, 1511 lines)
- `gan-harness/generator-state.md` — this file

---

# Generator State — Iteration 002

## What Changed This Iteration

Addressed all 3 reviews (gan-evaluator AUTO-FAIL, design-review 3 Critical, a11y-audit 3 Serious).

### Convergent fix — sample data math (gan #1, design C1)
- Rewrote `buildSampleCsv()` (~lines 470-540). Removed "dump residual into last row" patch. Now two-pass:
  1. Generate per-row raw costs with deterministic jitter, accumulate raw total.
  2. Compute single `scale = TARGET_TOTAL / rawTotal`, multiply every row uniformly; sub-cent residual goes only on the final row (≤$0.01 visible).
- Added per-row token jitter so rows look distinct in the table.
- Aggregator's per-request top now collapses to (date, model) groups → top-10 surfaces 10 meaningfully different highest-spend day-model pairs ($40.86 → $20.85 range) instead of 10 near-identical raw rows. Added `requests` column to the top table to expose group sizes.
- Verified: sum still $847.23, no outliers, no 05-31 spike, daily peak $56.26 on 05-22 (matches profile).

### Stanza separator — single mono divider (design C2)
- Dropped the literal `── ` prefix on H2 labels AND the 1px hairline `.rule` span.
- `renderStanzaHead()` now builds H2 as `[──][label][──────…]` — all U+2500 box-drawing in mono, single baseline, single color. CSS uses `display:flex; align-items:baseline` with `flex:1; overflow:hidden` on the fill span. Page reads as continuous stdout.

### Mobile chart overflow (design C3)
- `.chart-wrap { overflow-x: auto }` + `.chart-svg { min-width: 560px }`. SVG no longer squashes at narrow viewports; horizontally scrolls instead. Matches the existing table treatment.

### A11y serious blockers
- **S1 sortable headers**: `<th><button class="th-btn"></button></th>` (APG pattern). `aria-sort` on `<th>`, `tabindex`/click/keydown moved to the native button. Dropped `role="button"` override.
- **S2 dangling aria-labelledby**: H2s now carry the matching IDs (`sec-model`, `sec-daily`, `sec-top`, `sec-selftest`), via a new `headingId` parameter on `renderStanzaHead()`.
- **S3 missing focus rings**: `.text-btn:focus-visible` and `.th-btn:focus-visible` now render `outline: 2px solid var(--accent)` with offset. Uses `outline`, not `box-shadow`, so the "single box-shadow declaration" selftest still passes.
- **M1 contrast**: `--text-muted` darkened `#88857e` → `#6e6c66` (≈4.67:1 on `--surface`, AA pass for body).
- **M3 footer outside main**: `<footer>` moved outside `</main>` → now the page-level `contentinfo` landmark. Added `.footer-inner` for centered 960px column.
- **M4 decorative dashes**: dashes wrapped in `<span aria-hidden="true">`; H2 label text is now just the plain label.
- **M5 aria-label on span**: removed `aria-label="version"` from the v0.1 span.
- Sort marker glyphs `▴/▾` → `↑/↓` for alignment (design M5).

### Variant C stance recovery
- **`$ tokenpath` prompt** added directly under header (mono, `$` in muted color).
- **Intro line** rewritten as a `//` mono comment: `// usage: paste anthropic.csv or openai-usage.json below — parsed in your browser`.
- **Sample-data banner → comment-line**: replaced the sunken-grey card with `// currently showing sample data — paste your own above to replace`. Removed `.sample-banner` and `.status-banner` CSS entirely; error/truncation states also use `.comment-line`.
- **Footer github link**: placeholder `github.com/tom/tokenpath` → real `https://github.com/htom78/tokenpath`.

## Verification

- `?selftest=1` — **34/34 pass**, headless.
- Anti-slop greps — all 15 bans still clear (linear/radial/conic-gradient count = 1 each, all in the selftest's own defensive regex string; no real declarations).
- Sample data: total $847.23, 5 models with weights 72.6/18.8/5.5/2.1/1.0, daily series smooth $15-56 range, no end-of-month spike.
- Top-10 table: 10 distinct rows, varied dates / requests / tokens / costs.
- Mobile (390×844 headless): prompt visible, comment-line state indicator visible, single-mono stanza heads, charts scroll horizontally without clipping.

## Known Issues / Deliberate Deferrals
- Design M2 (hover-readout placement) — left as-is for iter-002; the readout sits inside the SVG and works on desktop.
- Design L1/L4 (footer font size, selftest position) — selftest section still appends below results; acceptable for `?selftest=1` mode only.
- CSO F-2 / F-3 — Phase 12 (real repo publish + telemetry-free CI).

## Dev Server
- URL: http://localhost:8090
- Status: running
- Selftest: http://localhost:8090/index.html?selftest=1
