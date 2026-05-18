# Voice: HN-veteran

## Show HN headline (one line, ≤80 chars)
Show HN: TokenPath — paste your Anthropic CSV, get charts. One HTML file, no JS deps.

## Hero / prompt-area text (~15-25 words)
`$ tokenpath` — parses an Anthropic CSV or OpenAI usage JSON into three charts and a top-10 table. Stays in the tab.

## Intro comment (the `// usage:` line, ~10-20 words)
`// usage: paste anthropic.csv or openai-usage.json — parsed in this tab, never sent anywhere`

## Empty-state banner (the `// currently showing sample data` line, ~10-15 words)
`// showing 31 days of sample data — paste your own export above to replace it`

## Footer text + privacy claim (~30-50 words across 1-2 lines)
```
// runs entirely in this tab. no server, no analytics, no CDN, no localStorage.
// ~24KB of HTML+CSS+JS, hand-rolled SVG charts, two self-hosted woff2 fonts.
// close the tab and the paste is gone. view source (⌘⌥U) — the whole tool is 1 file.
// source : github.com/htom78/tokenpath
```

## Anchoring rationale

**Headline.** HN front-page Show HNs that land for tools share a pattern: factual object + one technical specificity that makes the claim falsifiable. "paste your Anthropic CSV, get charts" is the object; "one HTML file, no JS deps" is the specificity a skimmer can verify in 3 seconds via View Source. Parallel: *Show HN: Caddy — HTTPS for any site, automatic*; *Show HN: Plausible — Google Analytics alternative, no cookies, 1KB*. Both lead with the object, end with the constraint. Refused: "privacy-first", "blazing-fast", "beautiful" — all unfalsifiable from the headline.

**Hero line.** Echoes the headline but names the actual deliverables (three charts, top-10 table) so a clicker who didn't read the headline knows what the tab will do. "Stays in the tab" is the architecture, stated flatly. Refused "your data never leaves your browser" — true but worn smooth by every privacy tool since 2019.

**Intro comment.** Keeps the `//` voice from Variant C (curl-output zine). Drops "below" because the textarea is right there — pointing to it is condescending. Adds "never sent anywhere" because that's the load-bearing claim and `parsed in your browser` alone is ambiguous (could still POST telemetry).

**Empty-state banner.** "31 days of sample data" is a concrete number — beats the generic "this is sample data". Anchors expectation: the user knows the shape of what they're looking at before they replace it.

**Footer.** Four lines, each one a checkable claim. `~24KB` is the Plausible/Caddy move — a single number that a reviewer can verify and that flatters the audience's taste for restraint. "hand-rolled SVG charts" + "two self-hosted woff2 fonts" tells the craft-demo story without saying "craft demo". The "view source — the whole tool is 1 file" line is the trust handshake: the architecture proves the privacy claim, not the other way around. Refused: lock emoji, "100% private" badge, "Made with ❤".
