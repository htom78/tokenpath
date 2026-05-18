# Design Review — TokenPath iter-001 (live)

**Date**: 2026-05-18
**Mode**: Simulated `/design-review` on running localhost:8090 build
**Inputs**: DESIGN.md (Swiss/Linear v1), design-shotgun.md (Variant C — curl-output zine)
**Artifacts**: `/tmp/tokenpath-desktop.png` (1440x900, above-fold), `/tmp/tokenpath-full.png` (1440x3200, full page), `/tmp/tokenpath-mobile.png` (390x844)

---

## Stance check — did the build hold Variant C?

**Verdict: Partially. Drifted toward "polite Swiss landing page" — about 60% of the curl-zine identity is on the page, the other 40% rendered as a generic dashboard.**

What still reads as Variant C:
- The footer is unambiguously curl-zine: four `//` comment lines, mono, `--text-secondary`. Excellent — that's the cleanest expression of the stance anywhere on the page.
- The wordmark `tokenpath/` with muted trailing slash, mono, top-left. Reads as a filesystem path / shell prompt.
- Stanza labels (`Spend by model`, `Daily spend`, `Top requests`) are mono — correct per spec.
- Headline `$847.23` in mono display — confident, content-shaped, would look wrong on a startup site.

What drifted away from Variant C toward generic dashboard:
- **The "── label ──" stanza separator was promised as a unified rule + label that mimics a CLI stanza divider. The build splits it into two media**: a literal mono `──` glyph string prepended to the H2 text, then a 1px CSS hairline span filling the rest. They don't align visually — the mono dashes sit on the baseline at small-medium darkness; the hairline floats at character vertical center at hairline darkness. The "this is a CLI rule" illusion breaks at every section header.
- **The intro line is plain sans prose**, not framed as a CLI invocation (`$ tokenpath …`). The mockup explicitly started with `$ tokenpath`. The build has no shell prompt anywhere — biggest single drift from the zine voice.
- **The "Use sample data / Clear" actions are sans text-buttons with underline.** Mockup specified `[≡ sample data]  [✕ clear]` brackets-and-glyph style. Underlined links read as web-content, not as command flags. (DESIGN.md actually backs the underline choice — but the result is that the *only* place on the page where the user takes action looks the least terminal-y. Tension between DESIGN.md and shotgun is unresolved; build sided with DESIGN.md.)
- **Sample-data banner**: rendered as a sunken-grey block with `←` glyph. Mockup wanted `// currently showing sample data` as a comment-line continuation of the zine voice. Banner-as-card is the more SaaS-feeling component on the page above the fold.

Net: the *page chrome* (header, footer, headline) holds Variant C. The *interactive surfaces* (buttons, banner, intro) drifted Swiss-landing. A first-time HN visitor would still recognize this as "not generic" — but the "wait, is this a webpage or a tool?" pause Phase 1 wanted is muted.

---

## Critical issues (must fix before iter-002 ships)

### C1 — Sample data math is broken; the headline chart is lying
**Severity**: Critical
**Selector**: `.chart-wrap` (Spend by model), `.chart-wrap` (Daily spend), `.top-table tbody tr:first-child`
**Evidence**: `/tmp/tokenpath-full.png`. Bar chart shows `gpt-4o-mini = $328.51 (38.8%)`. Daily chart shows ~$0 across all days with one spike to ~$400 on 05-31. Top table row #1 is `2026-05-31, gpt-4o-mini, 670 tokens, $323.01` — a single 670-token request costing $323. Specs in `buildSampleCsv()` say gpt-4o-mini is 4% weight at $0.0119/req.

**Root cause**: `buildSampleCsv()` ends with an "adjust last row to hit $847.23 exactly" patch. The last row generated happens to be the last model in the loop on the last day → gpt-4o-mini on 05-31. The diff (~$323) is dumped into that single row's `cost_usd`. Per-request granularity means that one bad row also becomes top-1 in the table and a 400× daily spike in the chart.

**Why this is Critical, not High**: every screenshot a HN reader sees has a chart that contradicts itself. Bar chart says opus is #1, but a model the README claims is cheap is shown at 39% of spend. The whole "trust the parser" wedge collapses if the sample data parser disagrees with itself.

**Fix**: distribute the rounding diff across rows proportionally, or distribute it across the dominant model's rows only (opus), or accept ±$0.05 drift and skip the patch entirely. The selftest at line 1327 (`Math.abs(aggCsv.totalCost - 847.23) < 0.05`) already allows the drift — just delete the patch block (lines 510-518).

### C2 — Stanza separator drift kills the load-bearing identity pattern
**Severity**: Critical (per the Variant C rubric — this is *the* pattern)
**Selector**: `.stanza-head` + `.stanza-head .rule`
**Evidence**: `/tmp/tokenpath-full.png`, every section header. The mono `──` prefix and the 1px hairline rule fill are at different y-positions and different visual weights. Reads as "label with weird leading characters, then a horizontal rule" instead of "one continuous CLI divider".

**Fix options (pick one)**:
1. Drop the mono `──` prefix from the H2 text entirely. Let the H2 sit at full mono weight, with a single hairline `flex: 1` rule to its right *and* a `--space-3` mono `──` segment to its left, all in `--text-muted` mono of matching glyph height. (Requires careful vertical alignment.)
2. Go full-text: replace the hairline span with a CSS `::after` of `repeating-linear-gradient` faked dashes — but that violates DESIGN.md's "no gradients". Skip.
3. Cleanest: render the entire stanza head as a single line of monospace dashes generated in JS to fill available pixel width given the H2's measured width. Pure text, pure mono, pure zine. ~15 LOC.

Recommend option 3 — it's the only one that delivers the "page = stdout" promise.

### C3 — Mobile chart overflow
**Severity**: Critical (acceptance criteria)
**Selector**: `.chart-wrap svg.chart-svg` at viewport ≤ 640px
**Evidence**: `/tmp/tokenpath-mobile.png` — the bar chart amount labels (e.g. `$3…`) are clipped at the right edge of the viewport. SVG `viewBox="0 0 720 H"` with `width: 100%` scales the whole chart down uniformly, but the `leftLabelW=200` + `rightLabelW=160` reserved gutters were designed for a 720px-wide chart. At 390px viewport, the gutters consume disproportionate space and the bars + right-side amount labels get squeezed and clipped.

**Fix**: at narrow widths, either (a) stack labels on top of bars instead of left/right, or (b) drop the trailing `(pct)` label and shrink `rightLabelW` to 90, or (c) wrap `.chart-wrap` in `overflow-x: auto` with a `min-width` on the SVG so it scrolls horizontally rather than squashes. Option (c) is most consistent with the table treatment already in the codebase.

---

## High issues

### H1 — No `$ tokenpath` prompt anywhere
**Severity**: High
**Selector**: would be a new element above `.intro` or replacing `.intro`
**Why**: The Variant C mockup opens with `$ tokenpath` on line 1 and closes with `$ _` on the final line. These two anchors are what make the "page is a terminal session" reading work. The current build has neither. Without them, the curl-zine sections in the middle read as "this designer likes monospace" rather than "this is shell output".
**Fix**: Add a single line `<p class="prompt"><span class="muted">$</span> tokenpath</p>` immediately under the header, mono, with the `$` in `--text-muted`. Optionally mirror with `$ _` (blinking caret optional) as the last line above the footer.

### H2 — Sample-data banner is too SaaS
**Severity**: High
**Selector**: `.sample-banner`
**Why**: Sunken-grey rectangle with `←` is the most card-like component on the page. Variant C wanted `// currently showing sample data` as a comment line. The `←` glyph reads as a UI affordance pointing the user "up there"; the `//` comment reads as program output narrating its own state.
**Fix**: replace `.sample-banner` with a `.comment-line` that renders `// currently showing sample data — paste your own above to replace` in mono `--text-muted`, no background fill, no padding box. Removes one rectangular container from the page; gains stanza consistency.

### H3 — Empty/error vs sample state is not visually distinct enough
**Severity**: High
**Selector**: `#status-region`, `#results`
**Evidence**: code review — empty state shows just the textarea + actions, no results below. Sample state shows the banner + everything. Error state shows a red banner. Three states share the layout above and diverge only below. That's actually fine — but the **first paint** of sample-state is indistinguishable from "user just pasted real data": same headline, same charts, same table. Only the small banner indicates it's sample.
**Fix**: when status is `sample`, render the headline + charts with reduced contrast (`opacity: 0.85`) or a subtle `--text-secondary` overlay on the headline number. Or: prefix the headline number with a mono `// sample:` tag when sample is active. Makes the difference glanceable instead of requiring banner-reading.

### H4 — Intro line wraps awkwardly and reads as marketing copy
**Severity**: High
**Selector**: `p.intro`
**Evidence**: `/tmp/tokenpath-full.png` — "Paste an Anthropic CSV or OpenAI usage JSON. Parsing happens here, in your browser." wraps to 2 lines and uses two sentences where one suffices.
**Fix**: trim to one line: "Paste an Anthropic CSV or OpenAI usage JSON — parsed in your browser." Or convert to mono comment style: `// usage: paste anthropic.csv or openai-usage.json below`. The latter resolves H1 simultaneously.

---

## Medium issues

### M1 — Daily chart Y-axis has no `$` sign on intermediate ticks at narrow viewports
**Severity**: Medium
**Selector**: `.axis-tick` in daily chart
**Note**: Currency formatter is used (`$0.00`, `$200.00`, `$400.00`) — correct. After C1 is fixed the scale will be reasonable and this is fine. Flagging only because the current $400 max is a symptom of C1.

### M2 — Bar chart hover-readout is invisible against the top-right of the chart
**Severity**: Medium
**Selector**: `.hover-readout` (svg `<text>` at `x: chartW - 4, y: 14`)
**Why**: Spec says tooltip is a single line at top-right. Implementation puts it inside the SVG viewBox with `y=14` — but the stanza head is *above* the SVG, so the readout sits 14px below the rule, overlapping the first bar's row label area. On desktop it works; on mobile the text-anchor=end label can overlap the rightmost bar amount.
**Fix**: move readout out of SVG, render as a `<div>` floated right inside `.chart-wrap`, position absolute above the SVG.

### M3 — Underlined text buttons look like links, not commands
**Severity**: Medium
**Selector**: `.text-btn`
**Why**: Discussed in stance check. DESIGN.md backs the underline choice. To resolve cleanly, lean into one direction:
- Stay Swiss: keep as-is, accept the drift.
- Lean zine: render as `[ use sample data ]` `[ clear ]` — bracket glyphs in mono, no underline, accent color on hover only. Matches the mockup verbatim.
Recommend the zine version since C1+C2+H1 are already moving the page back toward the shotgun stance.

### M4 — Table "Top requests" first column has hover left-border but no other affordance
**Severity**: Medium
**Selector**: `table.top-table tbody tr:hover td:first-child`
**Why**: The 2px accent left-border on row hover is a clever negative-space-into-line move — but it's so subtle that desktop users may not notice rows are even hoverable. Per DESIGN.md this is intentional restraint. Acceptable, but consider raising the border to 3px or adding `cursor: default` so the cursor doesn't change to text-select on the row.

### M5 — Sort markers `▴ ▾` use Unicode triangles in mono — alignment is off
**Severity**: Medium
**Selector**: `table.top-table thead th .sort-marker`
**Why**: Mono fonts render these triangles at varying heights — JetBrains Mono renders them centered, SF Mono raises them. Visual jitter on a header column.
**Fix**: use ASCII `^` / `v` for guaranteed alignment, or use `↑` / `↓` arrows. Or drop sort markers entirely and rely on `aria-sort` only — the table is small enough that a user testing sort can see the order change.

---

## Low issues

- **L1**: Footer uses `--text-body` (16px) for `//` lines — slightly large vs the rest of the page rhythm. Consider `--text-small` (14px) for `//` body lines, keeping `lead` at 16px.
- **L2**: `.wordmark` `letter-spacing: -0.01em` — fine for the display number per DESIGN.md but the spec called this out *only* for display, not the wordmark. Minor consistency.
- **L3**: `:focus-visible` on text-buttons removes box-shadow but only shifts color — keyboard users get less affordance than mouse users get on hover. Consider adding a subtle 2px underline-grow or accent dot.
- **L4**: Selftest output stanza will render below the footer if `?selftest=1` is set — breaks the "footer is the closing comment" reading. Move selftest above the footer or hide footer when selftest is rendering.

---

## What works (counter-balance — don't regress)

1. **Footer.** Best single element on the page. Four `//` lines, monospace, no badges, no icons, links inline. Holds Variant C cleanly. Don't touch.
2. **Wordmark with muted slash.** Reads exactly like the spec intends — filesystem path, tool not brochure. The mono + slash-color treatment lands.
3. **Headline number.** Mono `$847.23` at display weight, tabular nums, caption underneath with metadata. This is the Swiss/Linear move done right.
4. **Chart palette discipline.** One blue hue family walking from `--chart-1` to `--chart-4`, neutral for "other". No rainbow, no decorative semantic colors. Even with C1's broken data, the *palette* is on-spec.
5. **No frameworks, no CDN, no Google Fonts.** View-source shows ~1500 lines of hand-written HTML/CSS/JS. The craft-demo identity is real, not cosplay. A reviewer cloning the repo will see exactly what DESIGN.md §10 promised.
6. **Selftest infrastructure.** 30+ assertions covering parser, aggregator, DOM, and anti-pattern checks (no gradient, no backdrop-filter, single box-shadow). The fact that they all pass while C1 is broken is itself a finding — they assert *structure*, not *plausibility*. Consider adding `aggCsv.byModel[0].costUsd > aggCsv.byModel[1].costUsd * 0.6` style sanity checks.
7. **Hairline-only structure, no cards above the fold (except banner).** Page does not feel like a SaaS dashboard. Hierarchy comes from type and whitespace, not from boxes. DESIGN.md §9 anti-AI-slop bans are observably respected.
8. **Tabular numbers actually align.** Visible in the bar chart amount column and the table cost column. The kind of thing a peer reviewer notices on second read.

---

## Top 3 for iter-002 (prioritized)

1. **C1 — Fix sample data so the headline chart is plausible** (10 LOC removal). This is non-negotiable — every screenshot of the project is currently a screenshot of a broken visualization. Until this is fixed, the project cannot be shared.
2. **C2 — Unify stanza separators into a single mono divider** (~15 LOC). This is the single highest-leverage change to recover the Variant C stance. One pattern, applied four times on the page, defines the entire visual identity.
3. **H1 + H2 + H4 as one bundle — add `$ tokenpath` prompt, swap banner to `//` comment, trim intro to a `//` usage comment.** Three small changes that together restore the curl-zine voice across the page's narrative flow (top → middle → state-indicator). ~30 LOC total. After this, the page reads top-to-bottom as one continuous CLI session — which is the whole point of picking Variant C in Phase 3.

---

## Stance check — final

**Iter-001 shipped a clean Swiss/Linear page with curl-zine accents at the top and bottom and a generic dashboard in the middle.** That's not a failure — it's a recoverable drift. The top 3 fixes above (C1, C2, H1+H2+H4 bundle) are ~55 LOC of changes that move the middle section back into the zine voice without touching the parts that already work. Iter-002 with those changes lands Variant C as promised.

If iter-002 ships without C1, the project should not be shared publicly regardless of how the design reads — a bill visualizer whose own sample bill misrenders is a credibility kill.
