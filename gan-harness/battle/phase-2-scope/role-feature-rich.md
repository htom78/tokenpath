# Role: Feature-Rich Advocate

## Position
**Ship 8 features in v1.** Single index.html, all client-side. The bar is not "MVP works" — it's "Show HN top comment is 'wow, that's everything I need'." Three-feature demos die in the comment thread the day they ship.

## The 8

1. **Paste JSON/CSV + sample data fallback** — empty state has a "Load sample bill" button. Acceptance: paste an Anthropic export, charts render <500ms; sample loads on first visit if localStorage empty.
2. **Total spend + breakdown by model (chart 1, donut)** — Acceptance: shows $ + % per model, sorted desc, "Other" bucket for <2%.
3. **Daily distribution (chart 2, bar/area)** — Acceptance: x-axis date, y-axis $, hover shows request count + $ for that day, handles 1-90 day ranges.
4. **Cost-per-request histogram (chart 3)** — Acceptance: log-scale buckets, surfaces the long-tail expensive outliers most users don't know exist. This is the "oh shit" chart.
5. **Top 10 most expensive requests (table)** — Acceptance: sortable, shows timestamp / model / tokens in/out / $; clickable row expands to show request prefix.
6. **Auto-derived project tags from request prefixes** — Acceptance: regex/heuristic groups (e.g. `combo-orch-*`, `claude-code-*`) into named buckets with $ totals. Zero config. The "holy crap it figured out my projects" moment.
7. **Export visualization to PNG** — single button, html2canvas inlined. Acceptance: one-click PNG of the dashboard suitable for tweeting. This is the viral loop. Without it, nobody shares.
8. **localStorage persistence + explicit Clear button** — Acceptance: paste persists across reload; "Clear data" button is visible, not buried; tooltip reaffirms "stored only in your browser."

## Why each carries its weight

- Charts 1-3 are table stakes — drop any and reviewers say "just three pie charts."
- Top-10 table (#5) is the **single most-screenshotted artifact** in any cost tool. Cut it and you lose every Twitter share.
- Project tags (#6) is the **only feature OpenAI's usage page doesn't have**. It's our differentiator. Without it we're a worse OpenAI dashboard.
- PNG export (#7) is the growth loop. A craft demo with no shareable artifact dies silent.
- Sample data (#1) — 60% of HN clickthroughs won't have a bill handy. No sample = bounce.
- localStorage (#8) — re-pasting on every visit kills the 2-week retention metric we already committed to in Phase 1.

## What I concede
Two iterations is tight for 8 features. I'm spending Phase 7 polish budget upfront. If chart 3 (histogram) bucketing logic eats iteration 2, we ship it ugly and accept design-review debt. I'd rather ship 8 rough than 3 polished.

## Counter-positions I reject

- **Minimalist (3 features)**: OpenAI's usage page already does 4 things and Reddit calls it "embarrassingly basic." Shipping less than the incumbent's worst version = instant dismissal in HN comments. The Refactoring UI principle here is **density beats sparseness for analytical tools** — a half-empty dashboard reads as unfinished, not minimal.
- **Power-user (rules engine / budgets / alerts)**: Wrong axis. Rules require persistence semantics (what fires when? where do alerts go?) that break the "stateless paste" mental model. Save for v2 if retention proves out.

## Conditions that change my position
- If iteration 1 ships features 1-5 and they already feel cramped on a 1280px viewport → drop #4 (histogram), keep 7.
- If html2canvas adds >40KB gzipped → swap PNG export for "copy chart data to clipboard."
- If founder's own pasted bill has <50 rows → tags (#6) won't have signal; demote to v1.1.

## Recommendation
**Ship 8. Density is the craft signal; a sparse dashboard reads as abandoned, not elegant.**
