# Role: Reality-Checker

## Stance
No position. Find fantasies + the meta-fantasy. Phase 1 locked TokenPath as a **portfolio/craft demo with a 90-day sunset trigger** — not a startup, not a growth product. Phase 2 advocates are already forgetting this.

## Meta-fantasy across all 3

**All three advocates are arguing scope as if PMF, retention, and a growth loop mattered.** Phase 1 said: TAM ~2-5k indie devs, Week-12 retention <5%, success = "HN front page + 3 devs paste weekly for 2 weeks, else sunset." Under that frame:

- Feature-Rich's "PNG export is the viral loop" — there is no growth loop to optimize. The doc says success is "HN landed + 3 weekly users." Building for virality is building for a goal that was explicitly retired.
- Power-User's "rules engine = the invitation to inhabit the tool" — inhabiting requires retention. Phase 1 conceded <5% MAU and called the project a calculator. Building IndexedDB + multi-month sessions for users who, by your own synthesis, won't return is theatre.
- Minimalist comes closest to the frame ("calculator-pattern retention means alerts fire into the void"), but still pitches the 3-chart selection as if HN comment defensibility is the goal rather than "is the artifact craft-worthy."

**The real question Phase 2 should be answering**: *"What scope demonstrates the cleanest possible single-file implementation as a portfolio artifact?"* — not "what scope wins HN" and definitely not "what scope retains power users." None of the three advocates framed it this way.

## Fantasies in Minimalist's case

1. **"Paste real Anthropic usage JSON → renders in <500ms"** — has anyone exported a real Anthropic usage JSON and looked at the schema? Anthropic's console exports a CSV with limited fields; OpenAI's usage page exports JSON but per-account-not-per-key; neither matches a clean "model, tokens_in, tokens_out, cost" row. Evidence demand: paste one real export into a gist before claiming the parser is trivial.
2. **"Sample-data button IS the onboarding"** — agreed in principle, but the fixture itself is non-trivial work (must look like a real bill, not lorem ipsum). Not costed in the "one weekend" estimate.
3. **"Done is the feature"** — true for shipping, false as a craft-demo defense. A portfolio piece is judged on the artifact's polish, not its ship speed.

## Fantasies in Feature-Rich's case

1. **"Top-10 table is the single most-screenshotted artifact"** — evidence? Cited as fact, sourced nowhere. The 6 dead Show HN bill viewers all had tables; none went viral on the table.
2. **"Project tags from request prefixes (#6)"** — Anthropic and OpenAI exports do NOT include request prefixes or system prompts in their billing CSVs. This feature requires data the user does not have unless they're logging client-side themselves. Likely unbuildable from a real bill.
3. **"html2canvas inlined"** — html2canvas minified is ~45KB and depends on browser rendering quirks. "Inlined into a single index.html" is plausible but pushes the file past the "I read the whole source in 5 min" craft-demo threshold.
4. **"Ship 8 rough rather than 3 polished"** — directly contradicts the craft-demo framing. A polished 3 is the artifact; a rough 8 is the graveyard pattern Phase 1 identified.
5. **"OpenAI's usage page does 4 things and Reddit calls it embarrassingly basic"** — citation needed; and even if true, our comparison is to the 6 dead clones, not to OpenAI.

## Fantasies in Power-User's case

1. **"⌘K palette in ≤200 LOC vanilla JS"** — fuzzy match + keyboard nav + scroll-into-view + a11y focus trap in 200 LOC is aggressive. Demand: write it first, then claim it.
2. **"10 rules eval in <50ms per row"** — fine, but presupposes a row schema (see fantasy #2 of Feature-Rich — the prefix data probably isn't in the export).
3. **"Rules engine is the invitation to inhabit the tool"** — the tool, per Phase 1, is not meant to be inhabited. Sunset in 90 days if no traction. Investing in stickiness for a product with a defined kill switch is backwards.
4. **"Six dead Show HNs died because they were minimal"** — unsupported. They may have died for any of: timing, no audience, broken parsers, no sample data, bad day-1 UX. Asserting "minimalism killed them" then pitching maximalism is a fallacy.
5. **"This exceeds the realistic iteration budget"** — power-user admits this in §What I concede, then proposes 7 features anyway. Self-refuting.

## Hard structural questions nobody asked

1. **Real bill format** — Anthropic console exports CSV (date, model, tokens, cost — no request-level detail). OpenAI usage exports JSON aggregated by day+model. Stripe-style line-items: not available to end users. **No advocate has confirmed which format they're parsing.** Until someone exports a real bill from their own account and pastes the schema into the spec, every parser claim is fiction. Per-request histograms (Minimalist #3, Feature-Rich #4) and request-prefix tagging (Feature-Rich #6) likely cannot be built from data users actually have.
2. **Charting without npm** — naïve hand-rolled SVG is ~150-250 LOC per chart type. 3 charts = ~600 LOC SVG. 8 charts = ~1500 LOC and a custom axis/scale/tooltip layer. Chart.js CDN violates "100% offline / view-source-and-understand." Inlining Chart.js minified adds ~70KB to a "single file." **Nobody specified which path. This is the single biggest hidden cost.**
3. **Empty state** — Only Minimalist and Feature-Rich mention sample data. Without it, Day-1 UX is "I have nothing to paste, bounce." Should be P0 across all positions.
4. **Iteration realism** — Feature-Rich pitches 8 features in 2 iterations; Power-User pitches ~7 incl. a rules engine + IndexedDB + ⌘K. Generators historically struggle past ~6 distinct features per pass without losing coherence on a single-file artifact. Both will overrun. Defer to founder, but flag.
5. **Data persistence vs privacy wedge** — Feature-Rich #8 and Power-User #3 propose localStorage/IndexedDB. The wedge "we cannot see your data" stays technically true, but UX must explicitly commit ("stored only in your browser, Clear Data button always visible") or the privacy story muddies. Feature-Rich at least names this; Power-User does not.
6. **"Single index.html" load time** — 8 charts + html2canvas + Chart.js inlined + sample fixture + rules engine could push the file past 500KB. At that size, HN visitors on mobile see a 3-second blank screen, which murders the "open the source, see it's trivial" craft signal.

## What I'd reject from synthesis

1. **Any feature that depends on per-request prefix / system-prompt data.** That data is not in user-accessible bill exports from Anthropic or OpenAI. Kills Feature-Rich #6, Power-User rules engine, and possibly Top-10 detail rows. Must verify before scoping.
2. **Any growth-loop / retention-engine framing.** Phase 1 retired this. PNG-for-virality, rules-for-stickiness, IndexedDB-for-MoM — all are answers to questions the project no longer asks. The right framing is "what scope produces the cleanest readable artifact for a portfolio piece that may sunset in 90 days." Synthesizer should weight the three positions through that lens, not through HN-comment defensibility.
