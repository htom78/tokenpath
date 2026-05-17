# Role: Team Analytics Advocate

## Position
Target 5-50 person AI-native startups from day 1. Multi-user dashboards, role-based access, departmental/project tagging, Slack budget alerts. Free solo tier as on-ramp, paid team tier ($99-$499/mo) as the actual business. Build the backend now, because the only version of this tool that earns money requires one.

## Strongest argument (one paragraph)
Indie-dev free tools are revenue graveyards — go look at the Show HN archive: hundreds of "track your OpenAI spend" weekend projects, zero with revenue. Solo developers spending $20/mo on Claude do not pay for observability on $20/mo. A 12-person AI startup burning $30k/mo on Anthropic, watching one rogue eval loop incinerate $4k overnight, will sign a $299/mo PO before lunch — and they need *who* did it, *which* feature owns it, and a Slack ping *before* the bill lands. That is the entire product. Helicone proves this exact trajectory: they launched free-forever for solos, discovered all revenue came from teams, and now their pricing page leads with team seats. Vercel did the same dance (hobby free, Pro/Enterprise pays the bills). Linear refused to even ship a solo tier for a year because team-first forces you to build the right primitives — workspaces, roles, audit logs — instead of retrofitting them after a year of single-user tech debt. TokenPath has one shot to pick its center of gravity. Pick the one with budget holders.

## What I concede
The single biggest counter is real: team-tier requires a backend, auth, multi-tenancy, RBAC, Slack OAuth, and a billing integration. For a solo builder that is a 3-month build, not a weekend. The single-index.html plan dies on day one of this strategy. I also concede B2B sales cycles are weeks-to-months even at startup scale, and the first 10 customers will require hand-sold demos, not a landing page. This is a harder road. It is also the only road with a destination.

## Counter-positions I reject and why
- **Privacy-first paste-only**: Cute demo, not a product. "Paste your CSV" cannot send a Slack alert at 2am when the bill is already on fire — and alerting is 80% of the value. Local-only is a feature flag inside a real product, not the product.
- **Power-tool single-user**: Every model provider's own dashboard plus five OSS clones already commoditize single-user analytics. Differentiation on "better charts for one person" is a race to zero. The unmet need is *coordination* — whose key, whose project, whose budget — which by definition requires more than one user.

## Conditions that would change my position
- 20+ unsolicited inbound emails from solo devs offering to pay before any team interest materializes.
- A credible signal that Anthropic/OpenAI ship native multi-user cost attribution within 6 months (kills the team wedge).
- Solo founder confirms they will not commit to a 3-month backend build — then drop to the power-tool position, not paste-only.

## Recommendation
Ship v1 as a closed beta to 5 hand-picked AI startups: hosted backend, Google SSO, project tags, Slack alerts, $99/mo with a 30-day free trial — no public launch until 3 of them are paying.
