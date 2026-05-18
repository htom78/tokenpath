# Voice: r/programming

## Title (if posted there, ~80 chars)

`TokenPath — paste your Anthropic/OpenAI bill into a single HTML file, see charts`

(Alt, slightly more opinion: `A single index.html that parses your LLM bill client-side. No backend.`)

## Hero / prompt-area text

```
$ tokenpath
// usage: paste anthropic.csv or openai-usage.json — parsed in your browser, nowhere else
```

(Keep the existing `$` sigil. The prompt + comment pattern is the entire hero. No tagline above it, no "Understand your AI spend" upsell. r/programming already knows what an LLM bill looks like — the comment is the pitch.)

## Intro `// usage:` line

```
// usage: paste anthropic.csv or openai-usage.json — parsed in your browser, nowhere else
// known limits: anthropic csv + openai json only. other vendors → parse error with a link to the schema. PRs welcome.
```

Two lines. The second is the r/programming-specific move: stating the limitation before a commenter does. "PRs welcome" is the one allowed gesture toward community without sounding like a foundation.

## Empty-state `// currently showing sample data` line

```
// currently showing sample data — paste your own above, or hit Clear
// (yes, there are 6 other tools that do this. this one is one file. that's the whole pitch.)
```

This is **the one humor moment**. It acknowledges the Show HN graveyard the SYNTHESIS already named — readers there will think it whether we write it or not, so we beat them to it without being smug. Remove the parenthetical if the second line ever feels load-bearing; the first line stands alone.

## Footer text + privacy claim

```
// tokenpath runs entirely in your browser
// no server. no telemetry. no cdn. no localStorage. no cookies, so no banner.
// close this tab → data is gone. view source (⌘⌥U / Ctrl+U) to verify — it's ~1500 lines, one file.
// source : github.com/htom78/tokenpath  ·  issues welcome, roadmap honestly small
```

Notes on choices:
- "no cookies, so no banner" — the absence-is-the-feature line from DESIGN.md §9, said once, dryly.
- "view source … it's ~1500 lines, one file" — concrete number invites verification. r/programming respects falsifiable claims; they distrust "100% private" badges.
- "roadmap honestly small" — preempts the inevitable "what's next?" comment. Matches the SYNTHESIS sunset clause without burying the user in startup-mortality talk.

## Anchoring rationale (why this voice for this audience)

r/programming's allergy isn't to marketing per se — it's to **unearned confidence**. Threads reward authors who name their tool's ceiling in the first paragraph and let the artifact carry the rest. So:

1. **Lead with the mechanism, not the benefit.** "Single index.html, parsed in your browser" is a technical claim the reader can verify in 10 seconds (open DevTools, watch Network panel stay empty). That's the entire trust play — same as DESIGN.md §10's "architecture-as-trust, not narrative-as-trust."
2. **One joke, then stop.** The parenthetical in the empty-state ("yes, there are 6 other tools that do this") is the single humor beat. r/programming forgives one dry aside; two reads as trying.
3. **State the limit before the commenter does.** "anthropic csv + openai json only … PRs welcome" — this neutralizes the top-voted reply ("doesn't support Azure/Bedrock/Together/Groq") by acknowledging it in the intro.
4. **Reuse the existing `// comment` voice.** The current index.html already speaks in lowercase mono comments. r/programming reads that as "the author writes code for a living" — exactly the recognition signal we want over polished marketing voice.
5. **Footer ends with a falsifiable claim, not a slogan.** "~1500 lines, one file" is checkable. Closes the loop the hero opened.

Word count target met (~370 words of rationale + copy).
