# Voice: dev-Twitter

## Tweet body if launching (~270 chars max)

shipped tokenpath: paste your Anthropic CSV or OpenAI usage JSON, get a real breakdown of where the money went.

one html file. no server. no api key. no telemetry. no cdn. no localStorage.

close the tab and the data is gone. view source to verify.

🔗 tokenpath.vercel.app

## Hero / prompt-area text (~10-20 words; needs to look quotable in a screenshot)

`$ tokenpath` — see where your AI bill went, without handing your API key to a stranger.

(Screenshot-friendly variant for the prompt line: **"paste the bill. read the breakdown. close the tab. that's the whole app."**)

## Intro `// usage:` line

`// usage: paste anthropic.csv or openai-usage.json — parsed in your browser, never uploaded`

## Empty-state `// currently showing sample data` line

`// currently showing sample data — paste yours above to overwrite (nothing leaves this tab)`

## Footer text + privacy claim

```
// tokenpath runs entirely in your browser
// no server. no api key. no telemetry. no cdn. no localStorage.
// close this tab → data is gone. view source (⌘⌥U / Ctrl+U) to verify the claim.
// source : github.com/htom78/tokenpath
```

## Anchoring rationale (why this voice converts in dev-Twitter feed)

dev-Twitter scrolls fast. The thumb stops on two things: a screenshot that looks like a tool (not a landing page), and a one-liner that brags by listing what's *absent*. TokenPath ships both — the curl-zine layout already reads as stdout, and the privacy story is genuinely a list of nots.

Three load-bearing moves:

1. **"Built X without Y" is the genre's strongest hook.** "Tracks your AI spend without an API key" / "no server, no telemetry, no cdn" is the same shape as "ships zero JS dependencies" or "auth without a backend" — tweets that routinely break 500 likes from the indie-dev quote-tweet crowd. The footer is literally that hook in list form, which is why I kept the four-nots structure and only added `no api key` (the strongest one, since it preempts the obvious "wait, how" reaction).

2. **The hero line has to survive being screenshot without the surrounding chrome.** "see where your AI bill went, without handing your API key to a stranger" reads as a complete thought on its own — no setup, no follow-up needed. That's the test: if the screenshot is the whole tweet, does the headline carry it? Yes.

3. **The `// comment` voice does the heavy lifting for trust.** SaaS landing copy ("Your data is safe with us!") triggers the dev reflex to disbelieve. Code-comment voice ("close this tab → data is gone. view source to verify") triggers the opposite reflex — devs trust comments more than marketing because comments are written by people who'll have to debug them. Phrasing the privacy commitment as a verifiable instruction (`view source`, `⌘⌥U`) instead of a promise is the move.

One emoji in the launch tweet (🔗), strictly because it visually anchors the link in a feed scan. Zero emoji in product chrome — DESIGN.md §9.4 bans them, and the audience would flag a 🔒 in the footer as a tell that the author doesn't actually trust the architecture to speak for itself.
