# Role: Power-User Advocate

## Position
**8 charts + custom rules engine + saved multi-month sessions + ⌘K palette + keyboard shortcuts.** Ship the surface area that signals "this was built by someone who uses it."

## The full set

1. **8 core visualizations** — daily spend, model mix (stacked), input vs output tokens, cost-per-1K trend, top-N requests by cost, hourly heatmap, cache hit ratio, cumulative MTD vs prior month. *AC: all render <100ms on 50K-row CSV; all keyboard-focusable.*
2. **Custom rules engine** — user defines regex rules against request metadata (model name, system prompt prefix, request size buckets) → assigns tag + color. Rules stored in `localStorage` as JSON, exportable. *AC: 10 rules eval in <50ms per row; live preview as you type the regex; sample rule pack ships in empty state ("agent-loops", "one-shots", "cache-warmups").*
3. **Saved multi-month sessions** — drop in May bill, then June bill, both retained in IndexedDB; MoM delta view auto-appears. *AC: switch months via `[` / `]`; clear-all is one keystroke + confirm.*
4. **⌘K command palette** — fuzzy search across rules, months, charts, export actions. *AC: ≤200 LOC vanilla JS, no fuse.js; ⌘K / Ctrl+K opens; Esc closes; arrow-keys + Enter.*
5. **Keyboard shortcuts** — `?` shows cheatsheet; `g d` jumps to dashboard; `g r` to rules; `e` exports current view; `/` focuses paste box.
6. **Export everything** — CSV of tagged rows, PNG of any chart, JSON of rules pack (shareable).
7. **URL-state sharing** — chart selection + active filters serialize to hash; reload restores. Privacy-safe (no data in URL, only view config).
8. **Budget line** — single number input, drawn as horizontal reference on cumulative chart. Trivial but it's the feature that converts curious → returning.

## Why power-user hooks matter for THIS audience

Vim, Obsidian, Emacs, Linear, Raycast — every tool that survived 5+ years gave power users a hatch. The locked audience is "indie devs spending >$100/mo on Claude/OpenAI." That is **by definition** the power-user quartile of the AI-dev population. They will not return to a tool that treats them like a normie. They tag their git branches, alias their shells, write Obsidian dataview queries for fun. A regex-rules engine isn't bloat for them — it's the **invitation to inhabit the tool**. Without it, TokenPath is one of the six dead Show HN bill viewers. With it, someone tweets "wait you can write rules?" and that's the entire growth engine.

## What I concede

Honestly: **this exceeds the realistic iteration budget for a single index.html session.** Phase 7 will have to defer something. My defer-priority: drop chart #7 (cache ratio) and chart #8 (cumulative vs prior month) before touching the rules engine. The rules engine is the differentiator; an 8th chart is not. If even the rules engine threatens the timeline, ship it as a v1.1 follow-up — but **scaffold the tag column in v1** so adding it later is mechanical, not architectural.

## Counter-positions I reject

- **Minimalist (3 charts, no rules)**: That's the dead Show HN pattern. Six of them shipped in 18 months and died. "Cleanest minimal viewer" is not a moat when minimal is trivial to clone. The synthesis already admits Week-12 retention is <5%; minimalism guarantees that floor.
- **Feature-rich without power features (8 charts, no rules/shortcuts)**: Loses the audience after week 1. Charts are read-once; configurability is what makes someone open the tab on Monday. Without rules, every user sees the same dashboard and there's nothing to *return* to.

## Conditions that change my position

- If a 200-LOC ⌘K palette proves infeasible after one honest attempt → drop palette, keep rules + shortcuts.
- If rules engine + IndexedDB pushes file past ~3000 LOC of inline JS → split saved-sessions to v1.1, keep rules.
- If founder's own dogfooding shows they don't write a single rule in week 1 → kill rules, I was wrong about the audience.

## Recommendation

**v1 = 6 charts + rules engine + saved sessions + ⌘K + shortcuts + URL-state + budget line.** Negotiable under pressure: charts 7-8, URL-state, multi-month (in that order). **Non-negotiable: rules engine.** That's the feature that makes the difference between "neat demo" and "finally a real tool."
