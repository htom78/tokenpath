# Phase 11 SYNTHESIS — Landing copy

**Battle**: HN-veteran / r/programming / dev-Twitter / Reality-Checker (copy edition)  
**Outcome**: Cherry-pick across 3 voices + apply Reality-Checker's missing-line fix.

## Reality-Checker's most important catch

**ALL 3 voices missed the runtime privacy proof.** Phase 1 SYNTHESIS literally said "open DevTools, watch Network panel stay empty" was the wedge. Every voice gestured at "view source" (proves the code) but none surfaced the Network panel test (proves the running code). RC added this as the new mandatory line.

## Lines killed by Reality-Checker

| Voice | Killed line | Why |
|---|---|---|
| dev-Twitter | "without handing your API key to a stranger" | TokenPath takes no API key. Compares against competitors product doesn't compete with. Implicit swipe at TOS-violating tier already killed in Phase 1. |
| r/programming | "(yes, there are 6 other tools that do this. this one is one file. that's the whole pitch.)" | "6 tools" unsourced — if commenter asks "name them" the joke becomes the thread headline screenshot |
| HN-veteran | "~24KB" claim | Falsifiable number with no build-time check. If iter-003 bloats to 38KB it's top-comment bait |
| r/programming | "PRs welcome" | Phase 1 sunset clause says project may die 2026-06-30. Mismatched commitment |
| All voices | "honestly small" / "real breakdown" / soft adjectives | Words doing work the nouns should do |

## Lines kept (with attribution)

- **Hero `$ tokenpath` prompt**: kept as-is (consensus across all voices)
- **Intro line 1** ← HN-veteran: `// usage: paste anthropic.csv or openai-usage.json — parsed in this tab, never sent anywhere` (drops "below" because textarea is right there)
- **Intro line 2** ← r/programming (limit-naming): `// known limits: anthropic csv + openai json only. other vendors → parse error.` (dropped "PRs welcome" per RC)
- **Empty-state** ← HN-veteran (concrete number): `// currently showing 31 days of sample data — paste your own above to replace it`
- **Footer line 1**: `// tokenpath runs entirely in this tab` (rephrased from HN-veteran's "browser" to "this tab" for specificity)
- **Footer line 2** (expanded multi-not list): `// no server, no api key, no account, no telemetry, no cdn, no localStorage, no cookies.` (combines all 3 voices' lists; `no api key` from dev-Twitter, `no cookies` from r/programming)
- **Footer line 3** ← **Reality-Checker's missing-line fix**: `// open devtools → network → paste your bill → confirm zero requests.` (NONE of the 3 voices had this — RC contributed)
- **Footer line 4** ← merged HN + r/prog: `// close the tab and the data is gone. view source (⌘⌥U / Ctrl+U) — the whole tool is one file.` (dropped the `~1500 lines` number per RC's pin-or-drop rule)
- **Footer line 5** ← github link (real, points to where Phase 12 will publish)

## Final copy as applied to index.html

```
$ tokenpath
// usage: paste anthropic.csv or openai-usage.json — parsed in this tab, never sent anywhere
// known limits: anthropic csv + openai json only. other vendors → parse error.

[textarea + buttons]

[results / sample-data state shows:]
// currently showing 31 days of sample data — paste your own above to replace it

[footer:]
// tokenpath runs entirely in this tab
// no server, no api key, no account, no telemetry, no cdn, no localStorage, no cookies.
// open devtools → network → paste your bill → confirm zero requests.
// close the tab and the data is gone. view source (⌘⌥U / Ctrl+U) — the whole tool is one file.
// source : github.com/htom78/tokenpath
```

## RC's "honest one-liner" (reserved for Show HN headline)

> **TokenPath — paste your Anthropic CSV or OpenAI usage JSON, get three charts. One HTML file. Open the Network panel and watch it not phone home.**

Object + deliverable + falsifiable test. Use as the Show HN title (truncate to ≤80 chars: drop "and watch it not phone home" → keep "open the network panel").

## Phase 11 cost

- 4 voices parallel: ~300K tokens / ~2 min
- This synthesis + edits + commit: ~12K
- **Phase 11 total: ~312K tokens / ~3 min**

## Phase 12 next

- Commit copy edits
- Redeploy
- Create htom78/tokenpath public repo, push, tag v0.1.0
- Write COMBO-FROM-ZERO-RETRO.md
- Verify github link from footer now resolves (not 404)
