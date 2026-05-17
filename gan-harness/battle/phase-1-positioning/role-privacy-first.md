# Role: Privacy-First Advocate

## Position
Paste-only, 100% client-side, no API key collection ever. User exports their monthly bill JSON/CSV from the Anthropic/OpenAI dashboard, pastes it in, gets a local-only visualization. No backend, no account, no analytics, no telemetry.

## Strongest argument
Billing data is the second-most-sensitive thing a dev hands over after the key itself — it leaks revenue, side projects, employer, experiment cadence. Every "just give us your API key" tool dies the same death on HN: the top comment is always "why do you need my key?" and the second is a link to a self-hosted alternative. Plausible built a real business on a single sentence ("no cookies, no personal data") against an incumbent (GA) that was free. 1Password's entire moat is "your vault never leaves your device decryptable." The local-first software movement (Ink & Switch, 2019) is now mainstream taste among exactly our audience: r/selfhosted, r/degoogle, HN, indie devs burned by Copilot terms-of-service drama and the Cursor pricing fiasco of 2025. "Paste your bill, we never see it, view source on the single index.html" is a wedge a solo builder can actually defend — because it requires zero trust infrastructure to earn trust. We turn our biggest weakness (no backend, no team, no SOC2) into the headline feature. A funded competitor literally cannot copy this without torching their roadmap.

## What I concede
The export-and-paste loop is friction. Most users will do it once, get a dopamine hit from the charts, and never come back. We lose the recurring-engagement product loop that an API-integrated tool gets for free, and we lose the "Slack alert when you hit $50 today" use case entirely. Retention will look terrible by SaaS standards. That's fine — we're not a SaaS, we're a tool. Calculators have bad retention too.

## Counter-positions I reject and why
- **API-integrated tier (even opt-in)**: The moment "send us your key" exists as a toggle, the HN headline becomes "TokenPath, which can read your API key" — opt-in doesn't matter, the surface area is the story. Trust is binary, not a slider.
- **Team analytics**: "Team" means accounts, means auth, means a backend, means we're now competing with Vantage / Helicone / CloudZero on their turf with no funding and no sales motion. We lose that fight on day one. Solo devs are an underserved niche precisely because the team-analytics players ignore them.

## Conditions that would change my position
If Show HN launch lands >200 points AND >30% of top-level comments explicitly ask for API integration (not "would be nice" — "I won't use it without"), then the trust narrative isn't the wedge we thought and we revisit. Below that bar, comment noise is just comment noise.

## Recommendation
Ship a single static `index.html`, paste-a-JSON-bill demo, "view source, we literally cannot see your data" as the H1, launch on HN as `Show HN: TokenPath — see your Claude/OpenAI spending without giving anyone your API key`.
