# Role: Minimalist

## Position
3 features. No more. Ship in one weekend. Worse is better.

## The 3

1. **Paste-and-parse with sample-data fallback**
   - Textarea accepts JSON (Anthropic + OpenAI usage export shapes) or CSV.
   - "Load sample bill" button populates a realistic fixture so HN visitors see the demo in 1 click.
   - Acceptance: paste real Anthropic usage JSON → renders in <500ms, zero network calls (verifiable in DevTools).

2. **Total spend + per-model breakdown (one chart)**
   - Big number on top: total $ for the pasted period.
   - Horizontal bar chart: $ per model (claude-sonnet, gpt-4o, etc.), sorted desc.
   - Acceptance: covers "where is my money going" in one glance, no scrolling.

3. **Per-request distribution (one chart)**
   - Histogram of cost-per-request (log-scale x-axis).
   - Reveals the long tail — the 1% of requests that eat 40% of budget.
   - Acceptance: user sees their expensive outliers without filtering, sorting, or clicking.

## Why each excluded thing is excluded

- **MoM compare**: Requires ≥2 months of pasted data. Day-1 users have 1 paste. Building for a state no user has is the #1 v1 killer.
- **Tagging**: Requires a tagging UI, persistence, a mental model the user has to learn. Kills the 30-second demo. v2 if anyone asks.
- **Export**: Browsers already screenshot. Copy-paste already works. "Export to CSV" of data the user just pasted in is a circular feature.
- **Budget alerts**: Requires persistence, recurring visits, notifications. Calculator-pattern retention (<5% MAU, per Phase 1) means alerts fire into the void.
- **Onboarding sequence**: The sample-data button IS the onboarding. A 4-step tour on a single-page tool is condescending.
- **Saved sessions**: Implies accounts or localStorage trust. Phase 1 wedge is "we cannot see your data." Storing it — even locally — muddies that story. Paste is the session.

## What I concede

The strongest counter is real: **HN commenters will say "this is just a chart of a CSV, I could do it in pandas in 4 lines."** They're correct. The defense is not feature count — it's that (a) the craft of the single-file implementation is the artifact, and (b) the indie dev with a $300/mo Anthropic bill does NOT want to write pandas at 11pm. Three features done cleanly beats eight features done at 70%.

## Counter-positions I reject

- **Feature-rich (8+ charts, tagging, compare)**: Violates the 2-iteration build budget. Every added feature is a surface for bugs, a delay to ship, and dilution of the "view source, it's just paste→chart" pitch. Phase 1 already named this project a craft demo — craft demos are judged on restraint, not surface area.
- **Power-user (regex filters, custom date ranges, drill-down tables)**: The power user already has pandas/duckdb. They are not the buyer. The buyer is the dev who wants an answer in 30 seconds and won't return for 3 weeks.

## Conditions that change my position

- Show HN lands front page AND 3+ devs request a specific 4th feature with the same name → add exactly that one feature in v1.1.
- A user pastes 3 months in one go and the per-request chart is genuinely unreadable → add a date-range scrubber (not MoM compare).
- Reality-Checker in Phase 3 proves the 3-feature build can't differentiate from the 6 graveyard projects → reconsider, but add depth in ONE feature, not breadth.

## Recommendation

**Ship paste-box + total/model-bar + per-request-histogram. One weekend. One HTML file. One Show HN. Done is the feature.**
