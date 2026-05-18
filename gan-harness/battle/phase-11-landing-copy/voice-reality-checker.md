# Voice: Reality-Checker (Copy Edition)

## Stance
No position. Find cope. Default verdict on every line: **NEEDS WORK** unless the architecture or a verifiable number backs it. Marketing voice that survives in isolation but dies under an HN top-comment audit gets struck.

---

## Cope in HN-veteran's copy

1. **Footer: "~24KB of HTML+CSS+JS, hand-rolled SVG charts, two self-hosted woff2 fonts."** — `~24KB` is a falsifiable claim and therefore load-bearing. Has anyone *measured* the built `index.html` lately? If iter-001/002 came in at 38KB the top comment is "your footer lies, it's 38KB on the wire, here's the curl." Either pin the number to a build-time check or change to "one HTML file, view source."
2. **"close the tab and the paste is gone"** — Technically true only because Phase 2 forbids `localStorage`. Fine *today*. The day someone adds an "export" or "remember last paste" feature, this line becomes a lie nobody remembers to update. Acceptable for v1 but mark it as architecture-coupled in a comment.
3. **"hand-rolled SVG charts"** — Phase 2 explicitly says "if iter-001 generator can't fit 2 charts cleanly, swap one for a simple top-5 stats table." If the contingency triggers, this footer ships a claim that's only 2/3 true. Soften to "SVG charts, no chart library" — same flex, robust to the fallback.
4. **Hero "Stays in the tab."** — Three words, but ambiguous to a non-dev skimmer (stays open? stays focused?). HN crowd parses it correctly; r/programming crossposters might not. Minor.

## Cope in r/programming's copy

1. **"(yes, there are 6 other tools that do this. this one is one file. that's the whole pitch.)"** — Phase 1 SYNTHESIS says "Six similar Show HN projects shipped + died in the last 18 months." Where's the source for "6"? If a commenter asks "name them" and the author can't, the dry aside becomes the thread's headline screenshot. Either footnote the six (link to a gist, even a stub) or change to "yes, others have tried this."
2. **"it's ~1500 lines, one file"** — Same problem as HN's `~24KB`: a number that has to be true at ship time. Wire it to `wc -l index.html` in CI or drop the number.
3. **"PRs welcome"** — Phase 1 sunset clause says the project gracefully dies by 2026-06-30 if Show HN flops. "PRs welcome" implies a maintainer who'll review them. Mismatch. Either commit to a review SLA in the README or say "PRs accepted, project is small and may sunset — see README."
4. **"roadmap honestly small"** — Good instinct, but "honestly" is the tell. Adjective doing work the noun should do. Cut to "roadmap is small."
5. **Alt title "A single index.html that parses your LLM bill client-side. No backend."** — "LLM bill" is jargon-adjacent; r/programming uses it, but the post will get crossposted. Not a fail, just noting.

## Cope in dev-Twitter's copy

1. **"without handing your API key to a stranger"** — **This is the worst line in any of the three voices.** TokenPath *doesn't take an API key at all* (Phase 1: paste-only, no key collection). So the hero brags about a property by contrasting against a competitor archetype that the product never even competes with. It's the "comparative claim naming competitors as inferior without evidence" pattern, and worse, it gestures at competitors who *do* take API keys (Power-Tool position, which Phase 1 killed because **Anthropic/OpenAI TOS forbid it**). Implying those competitors are "strangers" is a swipe at a class of tools that are violating TOS regardless of TokenPath's existence. Cut.
2. **"a real breakdown of where the money went"** — "real" is doing the same work "honestly" did in r/programming. Unfalsifiable adjective. The breakdown is just *a* breakdown.
3. **🔗 emoji in the launch tweet** — Defensible (the rationale even names DESIGN.md §9.4 to wall it off from product chrome). But §9.4 is absolute: "No emoji icons anywhere in product chrome." A launch tweet isn't product chrome, so the rule technically doesn't apply — but the tweet *will* be screenshotted and shown next to the product. Suggest dropping the 🔗; the URL is its own visual anchor.
4. **Screenshot variant: "paste the bill. read the breakdown. close the tab. that's the whole app."** — Borderline "Just X your Y" condescension. Saved by being declarative rather than imperative-at-the-user, but only just. Acceptable.
5. **"no api key" in the four-nots list** — Stronger than HN/r-programming's lists *because* the product genuinely doesn't accept one. Keep. (This is the line that should have replaced #1 in the hero.)

---

## The line nobody wrote that should be there

**"Open DevTools → Network tab → paste your bill → confirm zero requests."**

Every voice gestures at "view source to verify" but none names the specific 10-second test that proves the privacy claim *at runtime*. View-source proves the code; the Network panel proves the running code. Phase 1 SYNTHESIS literally calls this out — "open DevTools, watch Network panel stay empty" is the wedge — and not one voice surfaces it as a copy element. That's the missing load-bearing line.

## What I'd refuse to ship if I were gatekeeping

- **HN-veteran**: the `~24KB` number, unless wired to a build-time check. Pinning a number you can't keep accurate is the most-common Show HN credibility-loss vector.
- **r/programming**: the "6 other tools" parenthetical, unless the six are named (gist link in the README is enough). Better to ship without the joke than ship with a number you can't defend in the comments.
- **dev-Twitter**: the entire phrase "without handing your API key to a stranger." Replace with a four-nots line that names what TokenPath actually is, not what it isn't compared to. Suggested swap: *"$ tokenpath — paste your Anthropic CSV or OpenAI usage JSON. parsed in this tab. no server, no key, no account."*

## The honest one-liner

> **TokenPath — paste your Anthropic CSV or OpenAI usage JSON, get three charts. One HTML file. Open the Network panel and watch it not phone home.**

That's the hero, no voice required. Object + deliverable + falsifiable test. Everything else in all three voice files is decoration around that sentence — useful decoration, but the sentence is the product.
