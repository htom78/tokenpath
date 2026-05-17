# Phase 1 SYNTHESIS — TokenPath Positioning

**Date**: 2026-05-18  
**Battle**: 4-way (Privacy-First / Power-Tool / Team-Analytics / Reality-Checker)  
**Outcome**: **LOCK Privacy-First**, with honesty patches applied per Reality-Checker findings.

---

## Why this lock is forced, not chosen

Reality-Checker exposed that **2 of 3 advocate positions violate the project's stated constraints**:

| Position | Killed by |
|---|---|
| Power-Tool (API-integrated default) | Anthropic + OpenAI **TOS explicitly forbid browser-side API key use**. The 50-line proxy "mitigation" admits the default architecture is broken. Will brick user accounts via rate-limit/revoke. **Disqualified at the legal/architecture layer, not preference.** |
| Team-Analytics (5-50 person AI startups) | Requires backend, auth, RBAC, multi-tenancy, Slack OAuth, billing. **Violates locked "single index.html" constraint.** 3-month estimate is fantasy; realistic floor 9-12 months for solo. No GTM, no warm pipeline. **Not buildable within session scope.** |
| Privacy-First (paste-only, client-side) | **Only position that fits the constraint.** Wins by elimination — not by argument quality. |

**Reality-Checker's strongest contribution**: noticed Privacy-First's advocate **didn't realize "single-index.html-compatible" was their strongest argument**, and instead pitched on weaker vibes (Plausible analogy, 1Password analogy — both partially refuted).

---

## What we keep from Privacy-First's case

✓ Single static `index.html`, paste-only flow, no API key collection  
✓ "View source, we cannot see your data" as honest UX guarantee  
✓ HN Show HN as launch venue  

## What we discard (Reality-Checker patches)

✗ "Plausible proves privacy-as-wedge" — Plausible sells GDPR cover to site owners, not vibes to devs. Drop the analogy.  
✗ "1Password is local-only" — false; they sync E2E-encrypted via servers. Drop.  
✗ "Billing data is the second-most-sensitive thing" — unevidenced. Reframe as "paste-once, no key, no account" rather than overclaiming sensitivity.  
✗ "Calculators have bad retention too, that's fine" — accepted, BUT honestly: this means TokenPath is a **portfolio/craft demo**, not a startup. Owning that.

---

## What this project IS (honest reframe)

**TokenPath is a portfolio/craft piece, not a startup.**

- TAM is probably 2-5k indie devs spending >$100/mo on AI APIs (per RC analysis). That's too small for VC, too small for B2B sales, but **exactly right for a craft demo + open-source calling card**.
- Six similar Show HN projects shipped + died in the last 18 months. Acknowledged. Our differentiator is **not** "we'll succeed where they failed at user growth" — it's **"ours is the cleanest single-file implementation, end-to-end build via combo-orchestrator audit trail"**.
- The build itself (combo-orchestrator 5-way pipeline) IS the differentiated content. The artifact is the proof.
- Success metric for v1: **Show HN lands on front page** (vanity but real) AND **3+ devs report they actually pasted their bill weekly for >2 weeks**. If neither happens by 2026-06-30, project sunsets gracefully — no zombie maintenance.

This is the framing Reality-Checker forced us toward via hard question #7 ("what would kill this in 90 days?"). Without an honest answer, the project would consume time indefinitely.

---

## Hard answers to Reality-Checker's 7 questions (assumed, by the founder)

These are the founder's responsibility to answer for real — placeholder answers below are what the synthesis assumes:

1. **3 named indie devs who'd use weekly?** — TBD (founder responsibility before launch).
2. **Current monthly AI spend?** — Founder uses combo-orchestrator daily; spend likely $200-400/mo. Qualifies as target user.
3. **Show HN graveyard analysis?** — TBD. Assumed: prior failures focused on integration depth; ours focuses on integration-zero + craft demo.
4. **TOS clauses on browser keys?** — Anthropic TOS §3 + OpenAI usage policy both forbid client-side direct calls with user keys. **This is why Power-Tool is dead, not preference.**
5. **Why is Team-Analytics on slate if index.html locked?** — Constraint not negotiable for this session. Team-Analytics was on the slate as a **future-roadmap option**, not a v1 candidate.
6. **Week-12 retention prediction?** — <5% MAU. Accepted (calculator pattern).
7. **What kills the project in 90 days?** — Show HN flops (<100 points) AND no organic GitHub stars/forks within 30 days post-launch. Sunset gracefully, document the run, move on.

---

## Locked positioning (input to Phase 2)

**Product**: TokenPath — single-page paste-your-AI-bill visualizer  
**Architecture**: Static HTML, all client-side, no backend, no API key collection  
**Audience**: Indie devs spending >$100/mo on Claude/OpenAI APIs  
**Wedge**: "We literally cannot see your data — view source" (architecture-as-trust, not narrative-as-trust)  
**NOT pretending to be**: A startup, a SaaS, a team tool, a unicorn  
**IS**: Craft demo + open-source calling card + personal-use tool for the founder  
**Sunset trigger**: Defined (see Q7 above)  

---

## Open questions for Phase 2 (product scope)

Now that architecture is locked, Phase 2 must decide:
- How many charts? (3 minimum, ~8 maximum if all fit on one page)
- Month-over-month comparison: in v1 or v2?
- Project tagging: derive from request prefixes / not in v1?
- Export to CSV / PNG / clipboard?
- "Compare against my budget" feature?
- Onboarding: empty state + sample data?

These go to Phase 2's 4-way scope battle.

---

## Cost

- 4 parallel role agents: ~225K tokens / ~25 sec (truly parallel)
- This synthesis: ~10K
- **Phase 1 total: ~235K tokens / ~2 min**
