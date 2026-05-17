# Design Shotgun — TokenPath v1 Layout Variants

**Date**: 2026-05-18
**Mode**: Simulated `/design-shotgun` — 3 distinct layout stances, one recommendation
**Scope locked by**: Phase 1 (Privacy-First craft demo) + Phase 2 (5 features, single index.html, hand-rolled SVG)

---

## Constraints carried in from prior phases

These are the rails. Every variant below has to fit inside them.

1. **Single `index.html`**, no CDN, no framework, no fonts from network
2. **5 features only**:
   1. Paste input (textarea + "Use sample data" + "Clear", auto-detect Anthropic CSV vs OpenAI JSON)
   2. Total spend headline + per-model horizontal bar chart (SVG)
   3. Daily distribution chart (SVG line/area)
   4. Top-10 sortable table (per-request or per-day depending on bill format)
   5. Empty-state preloaded with sample data + dismissable banner
6. **Privacy footer is part of the trust contract** — must be visible, not below-fold-on-purpose
7. **Audience**: indie devs spending >$100/mo on Claude/OpenAI APIs — they read HN, they ship side projects, they hate dashboard-by-numbers SaaS aesthetics
8. **Identity**: craft demo. The page itself is the calling card. Generic-SaaS-blue is failure.

These constraints are why the variant space is narrower than a typical shotgun — we're not deciding "what is this product", we're deciding **how the five locked sections sit on one page in a way that reads as craft, not template**.

---

## Variant A — "Stripe-Docs vertical scroll"

**Reference**: Stripe's `/docs` long-form reading flow + Pieter Levels' single-column indie aesthetic. Everything stacks. You scroll. There is exactly one column of attention.

### ASCII mockup

```
+----------------------------------------------------------------------------+
|  tokenpath                                              [view source ⤴]    |
+----------------------------------------------------------------------------+
|                                                                            |
|   Paste your Anthropic CSV or OpenAI usage JSON below.                     |
|   Nothing leaves your browser. We literally cannot see it.                 |
|                                                                            |
|   +------------------------------------------------------------------+     |
|   |                                                                  |     |
|   |  date,model,input_tokens,output_tokens,cost_usd                  |     |
|   |  2026-05-01,claude-sonnet-4-5,12400,3200,0.41                    |     |
|   |  2026-05-01,claude-opus-4-5,8100,2400,1.22                       |     |
|   |  ...                                                             |     |
|   |                                                                  |     |
|   +------------------------------------------------------------------+     |
|                                                                            |
|   [ use sample data ]   [ clear ]                                          |
|                                                                            |
|   ⓘ this is sample data — paste your own above to replace it               |
|                                                                            |
+----------------------------------------------------------------------------+
|                                                                            |
|   $847.23  this period, 12,481 requests                                    |
|                                                                            |
|   by model                                                                 |
|   claude-opus-4-5      ████████████████████████████████  $412.10           |
|   claude-sonnet-4-5    ████████████████████             $298.44            |
|   gpt-4o               ████████                          $87.12            |
|   claude-haiku-4-5     ███                               $32.80            |
|   gpt-4o-mini          █                                 $16.77            |
|                                                                            |
+----------------------------------------------------------------------------+
|                                                                            |
|   daily spend                                                              |
|                                                                            |
|       ▲                                                                    |
|   $80 │                            ╱╲                                      |
|       │                       ╱╲  ╱  ╲          ╱╲                         |
|   $40 │      ╱╲    ╱╲   ╱╲   ╱  ╲╱    ╲   ╱╲   ╱  ╲                        |
|       │ ╱╲╱╱  ╲╱╱╲╱  ╲╱╱  ╲╱╱           ╲╱╱  ╲╱    ╲╱╲                     |
|    $0 └──────────────────────────────────────────────────▶                 |
|        may 1                                          may 31               |
|                                                                            |
+----------------------------------------------------------------------------+
|                                                                            |
|   top 10 most expensive days                                               |
|                                                                            |
|   date ▼          requests    top model              cost                  |
|   ─────────────────────────────────────────────────────────────            |
|   may 22             612      claude-opus-4-5      $74.10                  |
|   may 14             498      claude-opus-4-5      $61.40                  |
|   may 28             401      claude-sonnet-4-5    $52.88                  |
|   may  9             387      claude-opus-4-5      $48.21                  |
|   may 17             340      claude-opus-4-5      $44.02                  |
|   ...                                                                      |
|                                                                            |
+----------------------------------------------------------------------------+
|                                                                            |
|   tokenpath runs entirely in your browser.                                 |
|   no servers, no analytics, no fonts from cdn, no localStorage.            |
|   close this tab and the data is gone.                                     |
|   [github →]   [how to export from anthropic →]   [from openai →]          |
|                                                                            |
+----------------------------------------------------------------------------+
```

### Information hierarchy reasoning

The reader's eye descends in a single column with five clear stops:

1. **Trust statement above the textarea** — privacy claim happens *before* you commit data
2. **Input** is wider than the analysis sections so it feels like "the action zone"
3. **Headline number + per-model bar** is the single answer the user came for
4. **Daily chart** is the secondary "where did this come from" beat
5. **Table** is the drill-down for the curious
6. **Footer reasserts the contract**

Every section is full-width within a ~720-820px reading column. There is no horizontal decision to make — only vertical depth.

### Strengths for this audience

- Reads like documentation a dev would trust, not a SaaS dashboard trying to upsell
- Single-column means iter-001 ships clean — no responsive layout fights
- The "no horizontal layout" choice is itself a craft signal (Pieter / Bellingcat / Stripe Docs all do this)
- Privacy footer feels earned because you scrolled past the work to get there

### Risks for this audience

- A dev with a $400/mo bill wants the chart **above-the-fold without scrolling**; this variant pushes the headline number below the input. After paste, "Use sample data" disappears but the input textarea still occupies premium real estate.
- Long-scroll on a desktop can read as "blog post" rather than "tool"
- Top-10 table at the bottom is functionally where it belongs, but a power user might want it adjacent to the chart for cross-referencing

---

## Variant B — "Bloomberg-terminal bento"

**Reference**: Bloomberg Terminal density + Vercel's bento card grids + Linear's "everything visible, nothing cluttered" discipline. A two-column grid below a sticky header. Information per square inch is the brag.

### ASCII mockup

```
+----------------------------------------------------------------------------+
| tokenpath  ·  $847.23 / 12,481 req / may 1–31     [paste] [sample] [clear] |
+----------------------------------------------------------------------------+
| input ▾  (collapsed — click to expand)                                     |
+----------------------------------------------------------------------------+
|                                       |                                    |
|  by model                             |  daily spend                       |
|                                       |                                    |
|  opus-4-5    ████████████  $412.10    |     ▲                              |
|  sonnet-4-5  ████████      $298.44    | $80 │           ╱╲                 |
|  gpt-4o      ███            $87.12    |     │      ╱╲  ╱  ╲       ╱╲       |
|  haiku-4-5   █              $32.80    | $40 │ ╱╲  ╱  ╲╱    ╲ ╱╲  ╱  ╲      |
|  gpt-4o-mini ▎              $16.77    |     │╱  ╲╱           ╲╱  ╲╱        |
|                                       |  $0 └──────────────────────▶       |
|  48.6% of spend is opus-4-5           |     may 1            may 31        |
|                                       |                                    |
|                                       |  peak: may 22 ($74.10)             |
|                                       |  median day: $27.32                |
|                                       |                                    |
+---------------------------------------+------------------------------------+
|                                                                            |
|  top 10 expensive days                                                     |
|                                                                            |
|  rank  date         requests   top model            cost      % of total   |
|  ──────────────────────────────────────────────────────────────────────    |
|   1    may 22          612     opus-4-5           $74.10        8.7%       |
|   2    may 14          498     opus-4-5           $61.40        7.2%       |
|   3    may 28          401     sonnet-4-5         $52.88        6.2%       |
|   4    may  9          387     opus-4-5           $48.21        5.7%       |
|   5    may 17          340     opus-4-5           $44.02        5.2%       |
|   6    may  3          312     opus-4-5           $39.88        4.7%       |
|   7    may 25          298     sonnet-4-5         $36.41        4.3%       |
|   8    may 11          287     opus-4-5           $34.10        4.0%       |
|   9    may 30          271     opus-4-5           $31.22        3.7%       |
|  10    may  6          265     opus-4-5           $29.88        3.5%       |
|                                                                            |
+----------------------------------------------------------------------------+
|  client-side only · no telemetry · no cdn · no localStorage   [src] [docs] |
+----------------------------------------------------------------------------+
```

### Information hierarchy reasoning

The hierarchy is **inverted from Variant A**: the answer comes first, the input retreats.

1. **Sticky header bar** carries the headline number + global actions — always visible
2. **Input collapses by default after first paste** — it's been used, get it out of the way
3. **Two-column grid** puts the model breakdown and daily chart side-by-side so the eye can correlate ("the opus spike on may 22 = the $74 day")
4. **Full-width table** sits below the grid where horizontal real estate actually helps it
5. **Footer compresses** to a single line because the privacy story is repeated less aggressively

This is the layout that respects a returning user: someone who's pasted before, knows the drill, wants the answer in one screen.

### Strengths for this audience

- Above-the-fold density matches what a $400/mo dev actually wants: "show me everything, I'll read it"
- Side-by-side chart correlation is genuinely useful analytical UX, not just decoration
- The collapsed input is honest — it acknowledges "you didn't come here to admire a textarea"
- Reads like Linear / Vercel / Bloomberg, three brands the audience already trusts aesthetically

### Risks for this audience

- Two-column grid + hand-rolled SVG = the iter-001 budget killer. Phase 2 SYNTHESIS explicitly flagged hand-rolled SVG as the variable that could overrun. Bento makes it worse.
- Privacy footer compressed to one line **undercuts the wedge from Phase 1** — "we cannot see your data, view source" deserves room to breathe, not a footer-bar truncation
- Sticky header with live total updates feels like SaaS analytics — exactly the genre Phase 1 said NOT to imitate
- Collapsed input on first load conflicts with the Phase 2 acceptance criterion: "First-load shows sample data already loaded with a banner". If the input is collapsed, the banner has nowhere natural to live.

---

## Variant C — "Curl-output zine"

**Reference**: `curl wttr.in` / `neofetch` terminal aesthetic + a 1995-style personal-site zine vibe + the way `bat` and `gh` render rich output in the terminal. The page LOOKS like a tool's stdout. Charts are ASCII-styled SVG. Input is a fenced code block. The whole page reads as one continuous "command output", with the privacy footer rendered as a closing comment.

### ASCII mockup

```
+----------------------------------------------------------------------------+
| $ tokenpath                                                                |
|                                                                            |
| ┌─ paste anthropic.csv or openai-usage.json ──────────────────────────┐    |
| │                                                                     │    |
| │ date,model,input_tokens,output_tokens,cost_usd                      │    |
| │ 2026-05-01,claude-sonnet-4-5,12400,3200,0.41                        │    |
| │ 2026-05-01,claude-opus-4-5,8100,2400,1.22                           │    |
| │ ...                                                                 │    |
| │                                                                     │    |
| └─────────────────────────────────────────────────────────────────────┘    |
|   [↵ parse]   [≡ sample data]   [✕ clear]                                  |
|   // currently showing sample data                                         |
|                                                                            |
| ── result ─────────────────────────────────────────────────────────────    |
|                                                                            |
|   period   : 2026-05-01 → 2026-05-31                                       |
|   total    : $847.23                                                       |
|   requests : 12,481                                                        |
|   format   : anthropic-csv (auto-detected)                                 |
|                                                                            |
| ── by model ───────────────────────────────────────────────────────────    |
|                                                                            |
|   claude-opus-4-5     │██████████████████████████████│  $412.10  (48.6%)   |
|   claude-sonnet-4-5   │███████████████████           │  $298.44  (35.2%)   |
|   gpt-4o              │██████                        │   $87.12  (10.3%)   |
|   claude-haiku-4-5    │██                            │   $32.80   (3.9%)   |
|   gpt-4o-mini         │█                             │   $16.77   (2.0%)   |
|                                                                            |
| ── daily ──────────────────────────────────────────────────────────────    |
|                                                                            |
|   $80 ┤                            ╱╲                                      |
|       │                       ╱╲  ╱  ╲          ╱╲                        |
|   $40 ┤      ╱╲    ╱╲   ╱╲   ╱  ╲╱    ╲   ╱╲   ╱  ╲                        |
|       │ ╱╲╱╱  ╲╱╱╲╱  ╲╱╱  ╲╱╱           ╲╱╱  ╲╱    ╲╱╲                    |
|    $0 ┼──────────────────────────────────────────────────                  |
|       may 1                                          may 31                |
|                                                                            |
| ── top 10 ─────────────────────────────────────────────────────────────    |
|                                                                            |
|     date          req     top model            cost                        |
|     ────────────────────────────────────────────────                       |
|   ▸ may 22        612     opus-4-5           $74.10                        |
|     may 14        498     opus-4-5           $61.40                        |
|     may 28        401     sonnet-4-5         $52.88                        |
|     may  9        387     opus-4-5           $48.21                        |
|     may 17        340     opus-4-5           $44.02                        |
|     may  3        312     opus-4-5           $39.88                        |
|     may 25        298     sonnet-4-5         $36.41                        |
|     may 11        287     opus-4-5           $34.10                        |
|     may 30        271     opus-4-5           $31.22                        |
|     may  6        265     opus-4-5           $29.88                        |
|                                                                            |
| ── // ─────────────────────────────────────────────────────────────────    |
|                                                                            |
|   // tokenpath runs entirely in your browser                               |
|   // there is no server. no telemetry. no cdn. no localStorage.            |
|   // close this tab → data is gone. view source to verify.                 |
|   //                                                                       |
|   // source : github.com/tom/tokenpath                                     |
|   // export : anthropic → console.anthropic.com/settings/usage             |
|   // export : openai    → platform.openai.com/usage                        |
|                                                                            |
| $ _                                                                        |
+----------------------------------------------------------------------------+
```

### Information hierarchy reasoning

The hierarchy is **rhetorical**, not visual. Every section is a `── label ──` rule that mimics a CLI output stanza. The reader's eye doesn't navigate spatially — it reads top-to-bottom as if scrolling through `tokenpath --pretty` output in a terminal.

1. **Prompt + textarea framed as a CLI invocation** — the input IS the command, the rest is stdout
2. **Result stanza** gives the four facts that matter (period, total, requests, format)
3. **Model + daily + top-10** each get their own stanza with a labeled rule
4. **Footer is a CLI comment block** — same monospace, same rhythm, so the privacy commitment reads as part of the program's honest output rather than legal boilerplate

This variant takes the strongest stance: the *visual identity itself* is the differentiator. Phase 1 said "the build IS the differentiated content." This variant says: "and the page is the artifact."

### Strengths for this audience

- Indie devs spending >$100/mo on APIs live in terminals. This is their native UI.
- Single monospace font (system mono — no CDN, satisfies Phase 2's no-network constraint trivially)
- Privacy footer rendered as `// comments` is the most elegant resolution of the "footer must be visible without screaming" problem in any of the three variants
- Strongest "craft demo" signal — no other Show HN bill-visualizer has shipped this aesthetic; instantly memorable on the front page
- Hand-rolled SVG aligns aesthetically with the page (block-character bars are basically ASCII; charts in `──┤├` rule style fit naturally)
- Zero generic-SaaS-blue risk

### Risks for this audience

- Monospace-everything has a ceiling: numbers align beautifully, prose gets tiring at length. Mitigated here because there's almost no prose.
- The aesthetic is polarizing — a subset of devs will read "terminal cosplay" rather than "craft". Phase 1 explicitly chose the craft-demo identity, so this is on-strategy, but it's not zero-risk.
- Accessibility: ASCII-art charts in real SVG must include proper `<title>` / `<desc>` and a screen-reader-friendly fallback table. Achievable, not free.
- A non-dev who lands on the page from a tweet may bounce in 2 seconds. Acceptable per Phase 1's audience lock (indie devs, not general consumers), but worth naming.

---

## Recommendation: **Variant C — Curl-output zine**

### Why this one, grounded in the prior phases

**Phase 1 said the project IS a craft demo, not a startup.** The success metric is "Show HN front page + 3 devs paste their bill weekly". That metric is won by being *aesthetically memorable*, not by being functionally superior to a dashboard that already exists six times in the Show HN graveyard.

Variant C is the only variant where the **layout itself carries the positioning**. Variants A and B are well-executed conventional layouts; a reviewer scrolling past them on HN sees "another bill visualizer, nicely done" and moves on. Variant C makes the reviewer stop and say *"wait, is this a webpage or is this a tool?"* — that pause is the entire Show HN front-page mechanic.

**Phase 2 forced the constraint set that makes Variant C cheap to ship**:

- Single index.html, no CDN, no fonts from network → system monospace is already the path of least resistance
- Hand-rolled SVG charts (flagged as the budget risk) → the terminal aesthetic *embraces* the chunky, low-fidelity look of block-character bars and rule-line axes. The "limitation" of hand-rolling becomes part of the visual language instead of a quality liability.
- 5 features and nothing else → terminal stanzas only work when each section is short. Variant C is hostile to feature creep, which is exactly the discipline Phase 2 locked.
- Privacy footer must be visible → rendering it as `// comments` integrates the trust contract into the artifact's voice instead of bolting it on.

**Variant A** is the safe pick. It would ship cleanly, please the existing audience, and disappear on HN. It optimizes for clarity at the cost of memorability. Wrong tradeoff for a craft demo whose success criterion is *being noticed*.

**Variant B** is the wrong pick on two independent axes:
1. The bento/sticky-header aesthetic is the *exact* "generic-SaaS-blue" silhouette Phase 2's last bullet warned against ("clean, opinionated, not generic-SaaS-blue")
2. It conflicts with Phase 2's empty-state requirement (collapsed input has no natural home for the "this is sample data" banner)
3. Side-by-side charts double the SVG layout complexity inside the iter-001 budget Phase 2 flagged as fragile

### What we accept by picking C

- Polarization risk: some devs will read it as "trying too hard". This is the cost of having a stance.
- Accessibility homework: SVG `<title>`/`<desc>` + an offscreen `<table>` fallback for chart data. Adds ~20 LOC, non-negotiable.
- Mobile rendering: monospace at narrow widths needs careful `min-width` on chart containers + horizontal scroll on the top-10 table. Solvable, must not be skipped.

### What we explicitly do NOT take from Variants A and B

- No sticky header (B) — kills the "page = tool output" illusion
- No two-column grid (B) — kills the linear-stanza rhythm
- No 720-820px reading column (A) — would force monospace into a magazine column width, which fights the terminal idiom

### Handoff to Phase 4 / `/design-html`

If this recommendation locks, the implementation brief is:

1. Single system-monospace stack: `ui-monospace, SFMono-Regular, Menlo, Monaco, "Cascadia Mono", "Roboto Mono", Consolas, monospace`
2. Two-color palette: terminal-paper background + ink foreground. One accent for active/hover states. No gradients. No shadows.
3. Section dividers as `── label ───…` rules, generated, not images
4. SVG charts: block-character bars for per-model; line chart with `┤├` axis ticks for daily
5. Input: real `<textarea>` styled as a fenced code block, with `placeholder` showing the CSV/JSON shape hint
6. Footer: rendered as `// comment` lines in the same monospace, with the source/export links inline
7. No CSS framework. ~200-300 LOC of hand-written CSS. The page should weigh under 25KB total.

---

## Cost (sim)

- 3 variants explored + 1 recommendation: this document
- No external model calls (simulated single-agent shotgun)
- Output: 1 markdown deliverable at `gan-harness/reviews/design-shotgun.md`
