# Phase 2 SYNTHESIS — TokenPath v1 Scope

**Date**: 2026-05-18  
**Battle**: Minimalist / Feature-Rich / Power-User / Reality-Checker  
**Outcome**: **Minimalist core + 2 polish items** (5 features total). Reality-Checker forced the cut.

---

## What Reality-Checker killed (and why we accept it)

| Killed feature | Reason |
|---|---|
| Project tagging (Feature-Rich #6) | **Anthropic CSV + OpenAI usage JSON do NOT include request prefixes or system prompts.** Schema-impossible. |
| Rules engine (Power-User signature) | Same — depends on per-request metadata that doesn't exist in real bill exports. |
| PNG export (Feature-Rich #7) | Project is a craft demo per Phase 1 lock — "screenshot/share viral loop" is PMF framing already retired. |
| Saved multi-month sessions (Power-User) | Iteration budget. Also: muddies the "paste-and-go" trust message — implies stateful tracking we don't actually do. |
| ⌘K palette + keyboard shortcuts (Power-User) | Overscoped for a 2-iteration build. Defer to v1.1 if ever. |
| Auto-tagging from prefixes (Feature-Rich) | Same schema-impossibility as project tagging. |

## What survives (locked v1 scope = 5 features)

| # | Feature | Acceptance |
|---|---|---|
| 1 | **Paste bill input** | Textarea + 2 buttons: "Use sample data" + "Clear". Accepts Anthropic CSV format AND OpenAI usage JSON format. Auto-detects which. |
| 2 | **Total spend headline + per-model breakdown** | One horizontal bar chart, hand-rolled SVG. Top of page. Header shows "$X.XX this period across N requests". |
| 3 | **Daily distribution chart** | Line or area chart of daily spend over the period. Hand-rolled SVG. |
| 4 | **Top 10 most expensive requests / days** | Sortable table. Adapts to whichever dimension the bill has (per-request vs per-day depending on format). |
| 5 | **Empty-state with sample data** | First-load shows sample data already loaded (Anthropic CSV format) with a banner "← this is sample data; paste your own above". Click "Clear" to empty. |

## Explicit non-features (commitments we MAKE to the user via UI)

- **No localStorage of pasted data** — paste is in-memory only. Reload = empty. This is a UI commitment shown in the privacy footer.
- **No analytics, no telemetry, no fonts from CDN, no JS from CDN** — page loads identically offline. Tested via DevTools Network panel disable.
- **View source** — link in footer to GitHub repo so users can verify.

## Architecture decisions forced by Phase 2

**Charting**: Hand-rolled SVG, no Chart.js CDN, no inlined library. 3 charts × ~150-200 LOC = ~500-600 LOC of SVG code. Reality-Checker called this out — accepted as part of "craft demo" identity. The hand-rolled charts ARE part of the calling-card value.

**Bill format support**: 
- **Anthropic**: CSV export (date, model, input_tokens, output_tokens, cost_usd)
- **OpenAI**: Usage page JSON export (similar shape)
- Auto-detect by checking first non-empty line: looks-like-CSV → Anthropic parser; looks-like-JSON → OpenAI parser
- If parse fails: clear error message + link to "how to export" docs

**Schema assumption is the v1 fragility**. If real bills don't match the assumed shapes, v1.1 fixes it. Reality-Checker correctly noted this is the single biggest unknown — we're proceeding with the assumption documented, not pretending it's verified.

## Iteration budget (input to Phase 5/7)

- iter-001: scaffold + parse + 2 charts + sample data + privacy footer
- iter-002: third chart + top-10 table + polish from review feedback
- iter-003: contingency for reality-checker blockers only

Hand-rolled SVG is the variable that could overrun. If iter-001 generator can't fit 2 charts cleanly, swap one for a simple "top 5 stats" table to stay in budget.

## What we explicitly didn't decide here

- Visual design / color palette / typography → Phase 3 (`/design-consultation`)
- Layout (single column vs two-column for chart + table) → Phase 3 (`/design-shotgun`)
- Specific copy for empty state + privacy footer → Phase 11 (landing copy battle)

## Phase 2 cost

- 4 parallel role agents: ~235K tokens / ~50 sec
- Synthesis: ~10K
- **Phase 2 total: ~245K tokens / ~2 min**

## Inputs locked for Phase 3

1. 5 features above
2. Single index.html, hand-rolled SVG charts, no CDN
3. Two bill formats: Anthropic CSV + OpenAI JSON
4. Empty state = sample data preloaded with banner
5. Privacy commitment surfaces in footer + empty state
6. Tone: craft demo, not startup — visual identity should reflect that (clean, opinionated, not generic-SaaS-blue)
