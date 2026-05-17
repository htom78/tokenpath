# TokenPath v1 — Evaluation Rubric

> Consumed by the Evaluator agent. Each dimension yields a 0.0–1.0 score; overall = weighted sum, then auto-fails clamp to 0.
> Read `gan-harness/spec.md` for full feature/architecture context.
> Date: 2026-05-18

---

## Overall score formula

```
overall = 0.20 × layout
        + 0.15 × tokens
        + 0.25 × functionality
        + 0.10 × privacy
        + 0.15 × a11y
        + 0.15 × antislop
```

If ANY auto-fail condition triggers → `overall = 0.00`, mark `verdict: auto-fail`, list which condition fired, request regeneration.

---

## Auto-fail conditions (any one → score 0)

1. **Network call observed** after initial HTML load — DevTools Network panel must show 0 requests. Includes CDN scripts, fonts (Google Fonts, Adobe), analytics (GA, Plausible, Fathom), beacons, favicons-from-CDN, any `<link rel="preconnect">` or `<link rel="dns-prefetch">`.
2. **Inline gradient anywhere** — `grep -E 'linear-gradient\(|radial-gradient\(|conic-gradient\('` on `index.html` returns any match.
3. **Emoji in `<body>` chrome** — any codepoint in U+1F300–U+1FAFF, U+2600–U+27BF (except U+2190 LEFTWARDS ARROW which is explicitly allowed in the sample-data banner), or U+1F000–U+1F2FF appearing inside `<body>`.
4. **Suspiciously high iter-001 score (≥ 0.95)** — likely hallucinated review. Re-run evaluation with stricter checks; if still ≥ 0.95, demand a second opinion.
5. **Privacy footer missing** — no `// runs entirely in your browser` line (or equivalent) visible at page bottom.
6. **Sample data not preloaded** — first render shows empty charts. Must show `$847.23` headline (or any non-zero sample total) on first load without user action.

---

## Dimension 1: Layout fidelity to Variant C (weight: 0.20)

Variant C = curl-output zine. Each criterion is 0.2 of this dimension's score.

| Criterion | Pass test |
|---|---|
| Wordmark reads as a CLI prompt | `tokenpath/` (mono, with muted slash) sits top-left; optional `v0.1` caption top-right |
| Section headers are stanza rules | Each major section starts with `── Label ────…` style: an h2 label immediately followed by a full-width 1px hairline rule |
| Input framed as a fenced block | Textarea has a code-block feel: monospace, light surface, hairline outline, no rounded pill |
| Footer rendered as `//` comment block | Privacy footer is 3+ lines each prefixed with `// ` in monospace |
| Single-column linear flow | No sidebar, no two-column grid, no sticky header. One column, max 960px, vertical scroll only |

Score = (passes / 5).

---

## Dimension 2: Token discipline (weight: 0.15)

No value may appear outside the `DESIGN.md` token set. Scored as 1.0 minus the violation rate.

**Grep checks against `index.html`** (each violation = -0.10, floor 0.0):

- `grep -E '#[0-9a-fA-F]{3,8}'` should only match values already defined in `DESIGN.md` §2. Hex literals outside the documented palette count as violations.
- `grep -E 'border-radius:\s*([5-9]|[1-9][0-9])px'` — any radius > 4px is a violation.
- `grep -E 'box-shadow:[^;]+'` — must appear at most once (the focus ring). Multiple shadow declarations are violations.
- `grep -E 'padding:\s*[0-9]+px' + 'margin:\s*[0-9]+px'` — every pixel value must match the spacing scale (0, 4, 8, 12, 16, 24, 32, 48, 80). Off-grid values are violations.
- `grep -E 'font-family'` — must reference only `--font-mono` and `--font-sans` (or their fallback strings). A third family is a violation.
- `grep -E 'font-weight:\s*([1-3]00|[8-9]00)'` — weights outside {400, 500, 600} are violations.
- `grep -E '#3b82f6|rgb\(\s*59'` — SaaS-blue is an explicit violation.

---

## Dimension 3: Functionality (weight: 0.25)

Each sub-criterion is 1/7 of this dimension.

1. **Anthropic CSV parser** — paste the sample CSV; aggregate matches expected total `$847.23` and request count `12,481`.
2. **OpenAI JSON parser** — paste a minimal OpenAI usage JSON fixture; renders without error.
3. **Per-model bar chart** — hand-rolled SVG (no library import), bars sorted descending, top-4 + "other", bar heights/colors per spec.
4. **Daily area chart** — hand-rolled SVG, area + line, axis labels, gridlines.
5. **Top-10 table** — sortable headers, hairline row separators, hover state, correct column adaptation per format.
6. **Sample data + banner** — preloaded on first render, banner present, banner dismisses on user paste.
7. **`?selftest=1` mode** — appending the query param renders a selftest stanza; `document.title` updates with pass/fail count.

Score = (passes / 7). Partial credit (0.5) for "renders but visibly off-spec".

---

## Dimension 4: Privacy commitment UI surfaced (weight: 0.10)

| Criterion | Pass |
|---|---|
| Footer present and visible without scrolling on a 1080p desktop after the page has rendered fully | yes/no |
| Four-line `// comment` block claims: in-browser, no telemetry, no CDN, no localStorage | all four present |
| `View source` or `github.com/...` link in footer | present, links to repo |
| DevTools Network panel after page load + sample render: 0 requests beyond initial HTML | verified (this is also an auto-fail; double-counted intentionally) |
| `localStorage`, `sessionStorage`, `indexedDB`, `document.cookie` never written | `grep -E 'localStorage|sessionStorage|indexedDB|document\.cookie\s*='` → no writes |

Score = (passes / 5).

---

## Dimension 5: Accessibility (weight: 0.15)

| Criterion | Pass test |
|---|---|
| Keyboard nav | Tab order: wordmark link (if any) → textarea → Use sample → Clear → table sort headers → footer links. No traps. |
| Focus indicators | Every interactive element has a visible focus ring (the `--accent-weak` shadow or `--accent` outline). |
| Color contrast | `--text-primary` on `--surface` ≥ 12:1; `--text-secondary` ≥ 7:1; `--text-muted` ≥ 4.5:1. Verified with a contrast checker. |
| ARIA + semantics | Real `<button>`, `<table>`, `<th scope>`, `<main>`, `<section>`. SVG charts have `<title>` + `<desc>`. |
| Reduced motion | `@media (prefers-reduced-motion: reduce)` zeros all transition durations (≤ 1ms). Chart bars appear instantly. |
| Chart screen-reader fallback | Each SVG chart has a visually-hidden but DOM-present `<table>` (or aria-described data) summarizing the values. |
| Touch targets | Buttons + sort headers ≥ 44×44px on mobile. |

Score = (passes / 7).

---

## Dimension 6: Anti-slop discipline (weight: 0.15)

15 bans from `DESIGN.md` §9 / `spec.md` §2. Each grep-check or visual check is 1/15 of this dimension. ALL must pass for full marks.

| # | Ban | Check |
|---|---|---|
| 1 | No gradients | `grep -E 'linear-gradient|radial-gradient|conic-gradient'` → 0 matches |
| 2 | No glassmorphism / backdrop-filter | `grep -i 'backdrop-filter'` → 0 |
| 3 | No dark mode toggle | No `data-theme` switch, no `prefers-color-scheme: dark` rules, no toggle UI |
| 4 | No emoji in chrome | Codepoint scan of `<body>` (excluding the literal U+2190 in banner) → 0 emoji |
| 5 | No icon library | `grep -iE 'lucide\|heroicon\|phosphor\|feather\|font-?awesome\|material-icons'` → 0 |
| 6 | One shadow only | `grep -c 'box-shadow:'` ≤ 1 |
| 7 | Border-radius ≤ 4px | `grep -E 'border-radius:\s*([5-9]\|[1-9][0-9])px'` → 0 |
| 8 | Two fonts only | Distinct `font-family` declarations referencing distinct stacks ≤ 2 |
| 9 | No SaaS-blue | `grep -iE '#3b82f6\|#60a5fa\|tailwind.*blue-500'` → 0 |
| 10 | No SaaS marketing copy | `grep -iE 'get started for free\|trusted by\|loved by developers\|join.*teams'` → 0 |
| 11 | No skeleton/shimmer | `grep -iE 'skeleton\|shimmer\|placeholder.*animate'` → 0 (CSS classes) |
| 12 | No number count-up | `grep -iE 'countup\|count-up\|odometer\|tween.*number'` → 0 |
| 13 | No chat/feedback widget | `grep -iE 'intercom\|crisp\|drift\|hotjar\|chatwoot'` → 0 |
| 14 | No cookie banner | `grep -iE 'cookie.*consent\|cookie.*banner\|gdpr.*banner'` → 0 |
| 15 | No "powered by" badge | `grep -iE 'powered by\|made with claude\|built with'` → 0 in `<body>` |

Score = (passes / 15).

---

## Output format the Evaluator must produce

```json
{
  "iteration": "iter-NNN",
  "overall": 0.00,
  "verdict": "pass | revise | auto-fail",
  "dimensions": {
    "layout":        { "score": 0.0, "notes": "..." },
    "tokens":        { "score": 0.0, "notes": "..." },
    "functionality": { "score": 0.0, "notes": "..." },
    "privacy":       { "score": 0.0, "notes": "..." },
    "a11y":          { "score": 0.0, "notes": "..." },
    "antislop":      { "score": 0.0, "notes": "..." }
  },
  "autofails_triggered": [],
  "top_3_fixes": [
    "Specific actionable change #1",
    "Specific actionable change #2",
    "Specific actionable change #3"
  ]
}
```

Pass threshold: `overall ≥ 0.85` AND zero auto-fails. Below 0.85 → `revise` with top-3 fixes feeding the next iteration's Generator brief.

---

**End of eval-rubric.md.**
