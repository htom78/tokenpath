# TokenPath v1 — Product Specification

> Generated from brief: "single-page paste-your-AI-bill visualizer, client-side only"
> Status: **LOCKED** — synthesis of Phases 1–4. Generator implements verbatim. Do not re-debate.
> Date: 2026-05-18
> Architect persona: trade-offs named, edge cases enumerated, NFRs explicit.
> Designer persona: token discipline, accessibility baked in, no ornament.

---

## 1. Vision

TokenPath is a **single static `index.html`** that visualizes an Anthropic CSV or OpenAI usage JSON bill, entirely in the browser. No backend, no telemetry, no CDN, no API key collection. It is a **craft demo** — the artifact itself is the calling card — not a startup.

The page is organized as if it were the **stdout of a CLI tool** (Variant C: "curl-output zine"): a prompt-like header, fenced-block input, `── label ──` stanza separators, and a `// comment` footer. The visual tokens (color, type, spacing) come from `DESIGN.md` — Swiss/International precision, off-white paper surface, single ink-blue accent, mono-for-headings inversion. The result is Linear-grade tokens organized in zine rhythm.

One-line identity: *A Müller-Brockmann poster rendered as `tokenpath --pretty` output.*

---

## 2. Design Direction (binding)

`DESIGN.md` is the visual SSOT. Every value below must reference a token from `DESIGN.md` §2–§5. No magic numbers, no inline hex, no off-grid spacing.

| Surface | Token (from DESIGN.md) |
|---|---|
| Page background | `--surface` (off-white, oklch 98.5%) |
| Textarea, table | `--surface-elevated` (pure white) |
| Sample-data banner, fenced-block backdrop | `--surface-sunken` |
| Headings, headline number | `--text-primary` + `--font-mono` (weight 600) |
| Body, banner copy, footer prose | `--text-secondary` + `--font-sans` |
| Axis ticks, captions, "this period across N requests" | `--text-muted` + `--font-mono` |
| Links, focused input border, primary chart bar | `--accent` |
| Focus ring (the **only** allowed shadow) | `box-shadow: 0 0 0 3px var(--accent-weak)` |
| Section divider rules, table rows | `--border-hairline` (1px) |
| Textarea outline, axis lines, table header underline | `--border-strong` (1px) |
| Parse error banner | `--danger` text on `--surface-sunken` |
| "Loaded N rows" toast | `--success` text on `--surface-sunken` |

### Layout philosophy (Variant C × DESIGN.md)

- **Single column**, max 960px (per DESIGN.md §6), centered, `--space-8` left/right desktop margins, `--space-5` mobile.
- Each section opens with a `── label ───────…` rule: an `<h2>` in `--font-mono` `--text-h1`, immediately followed by a full-width `<hr>` styled as `--border-hairline`. Together they read as one CLI stanza header.
- Vertical rhythm between stanzas: `--space-7` (48px).
- Wordmark: `<h1>tokenpath<span class="slash">/</span></h1>` (mono, 500, slash in `--text-muted`), with right-aligned `v0.1` caption.
- Privacy footer: rendered as four `// …` lines in `--font-mono`, `--text-secondary`, sitting below a `--border-hairline` rule and `--space-7` of breathing room.

### Anti-AI-Slop Ban List (reproduced verbatim from DESIGN.md §9 — all 15, all grep-able)

1. **No gradient hero backgrounds.** No `linear-gradient(135deg, #667eea, #764ba2)` or any cousin. The accent appears as solid ink, never as a sky.
2. **No glassmorphism / backdrop-filter blur panels.** Pure decoration, signals 2021 dribbble template.
3. **No dark mode toggle in v1.** Dark mode by default has become the "I don't want to make a color decision" choice. Pick light, own it.
4. **No emoji icons anywhere in product chrome.** No 🔒 in the privacy footer, no 📊 next to "Spend by model", no 🚀 anywhere. The literal `←` in the sample-data banner is text, not an icon. (Emojis in README are fine. In `<body>`, banned.)
5. **No icon library at all.** No Lucide, no Heroicons, no Phosphor.
6. **No shadow tokens beyond the one focus ring.** No `box-shadow: 0 4px 6px rgba(0,0,0,0.1)` cards.
7. **No border-radius above 4px.** Inputs and the (one) banner sit at 2px. Buttons are text, no radius.
8. **No three-font stack.** Two families. Mono + sans, done.
9. **No SaaS-blue (`#3b82f6`, Tailwind blue-500 and relatives).** Our accent is `oklch(45% 0.13 250)`.
10. **No "Get started for free" / "Trusted by 10,000+ teams" / "Loved by developers" copy.**
11. **No skeleton loaders / shimmer placeholders.** Parse is synchronous.
12. **No animated number count-ups** on the headline `$1,247.32`.
13. **No floating chat bubble, no Intercom, no feedback widget.**
14. **No cookie banner.** There are no cookies.
15. **No "Powered by [thing]" badge in the footer.**

Generator: every one of these must be grep-checkable as absent. The Evaluator will run `grep -i` on each.

---

## 3. Features (5 locked, per Phase 2)

### Feature 1 — Paste bill input

**Description**: Single `<textarea>` styled as a fenced code block (mono, `--surface-elevated` background, `--border-strong` outline, 2px radius, `--space-4` padding, min-height 180px). Placeholder shows a literal CSV/JSON shape hint. Below: two **text buttons** (not filled rectangles) — `Use sample data` and `Clear` — separated by `--space-5`, with `border-bottom: 1px solid currentColor; color: var(--accent)`.

**Acceptance criteria**:
- Pasting valid Anthropic CSV → autodetects, parses, renders all charts + table within one frame (no spinner).
- Pasting valid OpenAI JSON → autodetects, parses, renders.
- Clicking `Use sample data` → loads the embedded sample, dismisses any prior parse error, shows the sample-data banner.
- Clicking `Clear` → empties textarea, clears all charts/table, hides banner, removes any error state.
- `:focus` on textarea: border switches to `--accent`, focus ring `box-shadow: 0 0 0 3px var(--accent-weak)`.
- Keyboard: textarea is reachable in tab order; both buttons are real `<button>` elements, focusable, Enter/Space activate.

### Feature 2 — Total spend headline + per-model horizontal bar chart

**Description**: Headline = display number `$X,XXX.XX` in `--font-mono`, weight 600, `--text-display` (48px), `letter-spacing: -0.01em`, `--text-primary`. Caption below: `this period across N requests` in `--text-caption`, `--text-muted`, mono. Below the caption: a `── Spend by model ──` stanza with a hand-rolled SVG horizontal bar chart.

**Bar chart specs**:
- One bar per model, sorted descending by cost.
- Bar height 24px, gap `--space-2` (8px).
- Bar fill walks `--chart-1 → --chart-2 → --chart-3 → --chart-4` for the top four. Models beyond rank 4 collapse into a single "other" bar using `--chart-4`.
- Right of each bar: dollar amount (mono, tabular-nums, `--text-primary`) and percentage in parens (`--text-muted`).
- Animation: bar width 0 → final over `--duration-normal` with `--ease-out`, **only once** on data load. Disabled under `prefers-reduced-motion`.
- Hover (desktop only): bar shifts from current `--chart-N` to `--text-primary` over `--duration-instant`. No tooltip popover; instead a single line of `--text-caption` text appears top-right of the chart region.

**Acceptance**: number is tabular-aligned with caption baseline; sample-data total = `$847.23` across `12,481` requests (Phase 4 spec values).

### Feature 3 — Daily distribution chart

**Description**: Hand-rolled SVG area chart of daily spend over the bill's period. Section opens with `── Daily spend ──` stanza header.

**Specs**:
- X-axis: dates, labeled at first and last day plus rough midpoint. Mono, `--text-caption`, `--text-muted`.
- Y-axis: dollars, 3–4 gridlines at rounded values, hairline `--border-hairline`.
- Area fill: `--chart-1` at 0.18 opacity; line stroke: `--chart-1` at full opacity, 1.5px.
- Axis lines: 1px `--border-strong`.
- Animation: area `clip-path: inset(0 100% 0 0)` → `inset(0 0 0 0)` over `--duration-normal`, once on data load. Reduced-motion: instant.
- ≥ 56 days: thin to every 2nd date label.
- Empty days = 0, not gaps.

### Feature 4 — Top-10 sortable table

**Description**: Section opens with `── Top requests ──` stanza header (label adapts to `── Top days ──` if the bill is per-day only). HTML `<table>` on `--surface-elevated`.

**Specs**:
- Columns adapt to format:
  - Anthropic CSV (per-request): `date | model | tokens | cost`
  - OpenAI JSON (per-day): `date | requests | top model | cost`
- Header row: `--text-caption` lowercased, `--text-muted`, sans, separated from body by `--border-strong`.
- Body cells: `--text-small`, mono for numerics with `tabular-nums`, sans for text.
- Row separator: 1px `--border-hairline`. **No zebra striping.**
- Hover: 2px `--accent` border-left on the row (negative-space-into-line). No background fill.
- Sortable: click header to toggle asc/desc. Active sort column shows a literal `▾` or `▴` (Unicode, not SVG/icon) inline.
- Right-align numerics, left-align text.
- Limit to top 10 rows always.

### Feature 5 — Empty state with sample data + privacy banner

**Description**: First page load → sample data already parsed and rendered, with a one-line banner above the result region:

```
← this is sample data; paste your own above
```

**Specs**:
- Banner: `--surface-sunken` background, `--text-body` `--text-secondary` sans, `--space-3` vertical / `--space-4` horizontal padding, no border, 2px radius.
- `←` is literal Unicode, not an icon.
- Banner disappears when the user pastes their own data.
- Sample dataset is embedded as a string constant in the `<script>` — Anthropic CSV format, ~60 rows spanning 2026-05-01 → 2026-05-31, totaling `$847.23` across `12,481` requests.

### Privacy footer (commitment surface, not a separate feature but required UI)

Rendered as four monospace `// comment` lines, `--text-secondary`, below a full-width `--border-hairline` and `--space-7` of breathing room:

```
// tokenpath runs entirely in your browser
// no server. no telemetry. no cdn. no localStorage.
// close this tab → data is gone. view source to verify.
// source : github.com/<owner>/tokenpath
```

First line gets `font-weight: 500` (subtle emphasis); links are `--accent` with `border-bottom: 1px solid currentColor`.

---

## 4. Architecture

### 4.1 Data flow

```
[user pastes string]
        │
        ▼
┌──────────────┐    detect format    ┌──────────────┐
│   raw text   │ ─────────────────▶ │   parser     │
└──────────────┘                     └──────┬───────┘
        │                                   │ rows: NormalizedRow[]
        │ on error                          ▼
        │                            ┌──────────────┐
        │                            │  aggregator  │ → {totals, byModel, byDay, top10}
        ▼                            └──────┬───────┘
┌──────────────┐                            │
│ error banner │                            ▼
└──────────────┘                     ┌──────────────┐
                                     │   renderer   │ → SVG charts + table + headline
                                     └──────────────┘
```

All transformations are **pure functions, immutable inputs**. Renderers receive aggregated structs and return DOM. State lives in one `state` object replaced via `setState({...state, ...patch})`.

### 4.2 Normalized row contract

```ts
interface NormalizedRow {
  date: string;           // ISO 'YYYY-MM-DD'
  model: string;          // e.g. 'claude-opus-4-5'
  inputTokens: number;    // 0 if unknown (OpenAI per-day rollup)
  outputTokens: number;   // 0 if unknown
  requests: number;       // 1 for per-request rows, N for per-day rollups
  costUsd: number;
}
```

### 4.3 State machine

```
   ┌─────────┐  load page  ┌─────────────┐
   │  init   │ ──────────▶ │  showing    │ ◀───┐
   └─────────┘             │   sample    │     │
                           └──────┬──────┘     │ click "Use sample data"
                       paste own  │            │
                                  ▼            │
                           ┌─────────────┐     │
                           │   parsing   │     │
                           └──────┬──────┘     │
                          success │  failure   │
                       ┌──────────┘            │
                       ▼                       │
              ┌─────────────┐           ┌──────┴──────┐
              │  showing    │           │   error     │
              │   user      │ ◀─────────│  (parse)    │
              └─────────────┘  fix paste└─────────────┘
                       │
                       │ click "Clear"
                       ▼
                  ┌─────────┐
                  │  empty  │
                  └─────────┘
```

States: `init | sample | parsing | user | error | empty`. Each state has one render path.

### 4.4 Bill format contracts (SCHEMA ASSUMPTION — v1.1 may adjust)

> **Important architect note**: real Anthropic and OpenAI exports were not inspected during planning. The shapes below are the v1 assumption. If real exports differ, v1.1 adjusts the parser; the UI contract is stable.

**Anthropic CSV** (assumed):
```csv
date,model,input_tokens,output_tokens,cost_usd
2026-05-01,claude-sonnet-4-5,12400,3200,0.41
2026-05-01,claude-opus-4-5,8100,2400,1.22
```
- Header row required; first line must match the column names case-insensitively in any order.
- Date: ISO `YYYY-MM-DD`. Reject other formats with a parse error.
- Numeric cells: integers for tokens, decimals for cost. Trailing `$` tolerated and stripped.
- One row per (date, model) at minimum; per-request granularity allowed (multiple rows per date+model).

**OpenAI usage JSON** (assumed):
```json
{
  "object": "list",
  "data": [
    { "date": "2026-05-01", "snapshot_id": "gpt-4o", "n_requests": 142, "n_context_tokens_total": 89400, "n_generated_tokens_total": 22300, "cost_in_dollars": 4.18 }
  ]
}
```
- Top-level: object with `data` array OR bare array.
- Each entry must have `date` + `cost_in_dollars` + a model identifier (`snapshot_id` or `model`).
- Per-day rollup expected; per-request not supported in v1.

**Auto-detect rule**: take first non-whitespace character of input. `{` or `[` → JSON parser. Anything else → CSV parser.

### 4.5 Edge cases (must handle, must test)

| Case | Behavior |
|---|---|
| Empty paste, click parse | No-op; remain in current state. No error flash. |
| Whitespace-only paste | Same as empty. |
| Malformed CSV (missing column) | `error` state, danger banner: `Could not parse: expected columns date, model, input_tokens, output_tokens, cost_usd. See README for export instructions.` |
| Malformed JSON (syntax) | `error` state, banner: `Could not parse JSON: <native error message, truncated to 120 chars>`. |
| Mixed format (CSV with JSON braces inside a cell) | Detector picks JSON, JSON parser fails, error banner. User must fix. |
| Bill > 10,000 rows | Parse synchronously; aggregation O(n); render unchanged. Target: parse + render ≤ 200ms for 10k rows on a 2020 MacBook Air baseline. If exceeded in iter-001, add a one-line `--text-muted` "parsing…" inline (per DESIGN.md §9 ban #11 carve-out). |
| Bill > 100,000 rows | Show warning banner: `Showing analysis of first 100,000 rows.` Truncate input. |
| Date range spanning > 365 days | Allowed. Daily chart thins date labels to monthly. |
| All-zero costs | Render charts with empty axes; headline shows `$0.00`. No division-by-zero crash. |
| Single model, single day | Render the bar chart with one bar; daily chart with one data point as a dot, not a degenerate line. |
| Unicode in model names | Pass through; mono font handles. |
| Very long model names (> 40 chars) | Truncate display with ellipsis; full name in `title` attribute. |

### 4.6 Self-test mode

`?selftest=1` appended to the URL → on `DOMContentLoaded`, before normal rendering, run an embedded test suite that:

1. Parses the sample CSV → expects 60 rows, total `$847.23`.
2. Parses a known OpenAI JSON fixture → expects N rows, total `$X.XX`.
3. Aggregates the sample → expects 5 distinct models, peak day = 2026-05-22 at `$74.10`.
4. Triggers each edge case from §4.5 → expects the documented state.

Results render as a stanza appended to the page:

```
── selftest ────────────────────────────────────
  parse anthropic csv      : pass
  parse openai json        : pass
  aggregate sample         : pass
  edge: empty paste        : pass
  edge: malformed csv      : pass
  ...
  TOTAL: 11/11
```

Failures render with `--danger` color and a one-line reason. Exit code is exposed via `document.title = "selftest: 11/11 pass"` so headless CI can read it.

### 4.7 Non-functional requirements

| NFR | Target | Trade-off named |
|---|---|---|
| Page weight (gzipped) | ≤ 30 KB total | No fonts shipped → fall back to system mono/sans. We lose Inter+JetBrains brand consistency; we gain zero-CDN compliance and instant load. |
| Time to interactive | ≤ 250ms cold load | Synchronous parse of preloaded sample fits in budget. |
| LCP | ≤ 1.0s | No images, no fonts, no async. |
| Parse + render 10k rows | ≤ 200ms (MBA baseline) | Single-pass parser, single aggregation walk. |
| A11y | WCAG AA: contrast ≥ 4.5:1 for body, ≥ 3:1 for large; full keyboard nav; `prefers-reduced-motion` honored; SVG charts have `<title>`+`<desc>` and an offscreen `<table>` fallback. | A11y SVG fallback adds ~30 LOC. Non-negotiable. |
| Browser support | Last 2 versions Chrome, Firefox, Safari. No IE. | Allows native `URL`, `Intl.NumberFormat`, `URLSearchParams`. |
| Offline | Page loads identically with DevTools "offline" toggled. Zero network requests after first byte. | The entire trust contract. Verified in eval. |

---

## 5. Visual Mapping: section → DESIGN.md tokens

| Section | Typography | Surface | Spacing |
|---|---|---|---|
| Wordmark `tokenpath/` | `--font-mono` 500 `--text-h1` `--text-primary`; slash `--text-muted` | `--surface` | `--space-8` from top |
| Intro line | `--font-sans` 400 `--text-body` `--text-secondary` | `--surface` | `--space-5` after wordmark |
| Textarea | `--font-mono` 400 `--text-small` | `--surface-elevated`, `--border-strong` 1px, radius 2px | `--space-4` internal, `--space-5` above buttons |
| Buttons | `--font-sans` 500 `--text-small` `--accent`, border-bottom 1px | transparent | `--space-5` between |
| Sample-data banner | `--font-sans` 400 `--text-body` `--text-secondary` | `--surface-sunken`, radius 2px | `--space-3` v / `--space-4` h |
| Headline number | `--font-mono` 600 `--text-display` `--text-primary` `letter-spacing: -0.01em` `tabular-nums` | `--surface` | `--space-7` above |
| Headline caption | `--font-mono` 400 `--text-caption` `--text-muted` | `--surface` | `--space-2` after number |
| Section label (`── Spend by model ──`) | `--font-mono` 600 `--text-h1` `--text-primary` | `--surface` | `--space-7` above, `--space-3` to hairline rule |
| Hairline rule | n/a | `--border-hairline` 1px full width | sits below label |
| Chart SVG | axis labels: `--font-mono` `--text-caption` `--text-muted` `tabular-nums` | no fill, breathes into `--surface` | `--space-5` after rule |
| Table header | `--font-sans` 400 `--text-caption` lowercased `--text-muted` | `--surface-elevated`, `--border-strong` underline | `--space-3` cells |
| Table body | mono numerics with `tabular-nums`, sans text, `--text-small` `--text-primary` | `--surface-elevated`, `--border-hairline` row sep | `--space-3` cells |
| Privacy footer | `--font-mono` 400 `--text-body` `--text-secondary`; first line 500 | `--surface` | `--space-7` above hairline, `--space-5` after |

---

## 6. Technical Stack

- **HTML**: one file, `index.html`, semantic (`<main>`, `<section>`, `<table>`, `<h1>`–`<h2>`, `<button>`).
- **CSS**: inline `<style>` block. All tokens as custom properties on `:root`. ~250–350 lines.
- **JS**: inline `<script>` (module not required). ~500–700 lines including parser, aggregator, SVG renderer, self-test, and sample data. No build step. No bundler.
- **No dependencies. Period.** No npm. No CDN. No fonts from network. No `<link rel="preconnect">`. No analytics. No service worker.
- **Repo layout**: `index.html` at root, optional `README.md`, optional `samples/` directory with raw fixtures. Nothing else required to run.

---

## 7. Evaluation Criteria (input to `eval-rubric.md`)

See `gan-harness/eval-rubric.md` for the weighted, machine-checkable rubric the Evaluator will consume. The four dimensions are:

- **Layout fidelity to Variant C** (0.20) — stanza rhythm, prompt-like header, comment-block footer.
- **Token discipline** (0.15) — no off-token color/spacing/radius/shadow.
- **Functionality** (0.25) — 3 hand-rolled SVG charts + sortable table + sample data + parse correctness + selftest passes.
- **Privacy commitment surfaced** (0.10) — footer present, four lines, view source link, no network calls observed.
- **Accessibility** (0.15) — keyboard, contrast, ARIA, reduced-motion, SVG `<title>`/`<desc>` + table fallback.
- **Anti-slop discipline** (0.15) — all 15 bans grep-clean.

**Auto-fail conditions** (any one → score 0, regenerate):
- Any network request observed after initial HTML load (CDN, Google Fonts, analytics, beacon).
- Any inline `linear-gradient(` or `radial-gradient(` in CSS.
- Any emoji codepoint in `<body>` chrome (the literal `←` U+2190 is text, allowed; emoji range U+1F300–U+1FAFF banned).
- Any iter-001 score ≥ 0.95 (suspected hallucinated review; force re-eval).
- Missing privacy footer.
- Missing sample data preload on first render.

---

## 8. Sprint Plan

### Sprint 1 — iter-001 scaffold (target: 70% of features, ≤ 0.75 eval)
- Goals: page loads with sample data, two charts render, parse works for Anthropic CSV.
- Features: 1 (paste input), 2 (headline + bar chart), 3 (daily area chart), 5 (sample data + banner).
- Definition of done: opens offline, sample renders, Use sample / Clear buttons work, privacy footer present, selftest stub returns at least parse + aggregate tests.

### Sprint 2 — iter-002 polish (target: 100% features, ≥ 0.85 eval)
- Goals: add table, add OpenAI JSON parser, complete selftest, full a11y pass.
- Features: 4 (top-10 sortable table) + OpenAI JSON parsing path.
- Definition of done: all 5 features pass acceptance, all edge cases handled, selftest 11/11, keyboard nav clean, reduced-motion verified.

### Sprint 3 — iter-003 contingency (only if iter-002 < 0.85)
- Goals: address specific Evaluator findings only. No new features.
- Scope: bug fixes, token-discipline corrections, ban-list violations, a11y gaps.

---

## 9. Open risks (named, accepted)

1. **Schema assumption may not match real bills.** v1 ships on assumption; v1.1 corrects. Documented in §4.4 and in the README.
2. **Hand-rolled SVG budget.** ~500–600 LOC across three charts. If iter-001 runs over, daily chart degrades to a sparkline (single path, no axis) and table moves earlier in the plan.
3. **System-mono ≠ JetBrains Mono.** We accept fallback to Menlo/Consolas/SF Mono. The brand consistency cost is real; the zero-CDN gain dominates.
4. **Polarizing aesthetic.** The curl-zine layout is on-strategy per Phase 1 ("be noticed on HN"), but will get "trying too hard" replies. Accepted.

---

**End of spec.md. Generator reads this verbatim. Evaluator scores against `eval-rubric.md`.**
