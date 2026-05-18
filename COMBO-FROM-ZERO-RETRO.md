# TokenPath — From-Zero Retrospective

> A single Claude Code session, 12 phases, 13 subagent dispatches across 5 frameworks (gstack / agency-agents / gan-harness / vercel / git+gh). End-to-end demo of combo-orchestrator on a brand-new project — from positioning decision to deployed v1.

**Live**: https://tokenpath.vercel.app  
**Repo**: https://github.com/htom78/tokenpath  
**Date**: 2026-05-18

---

## What we built

**TokenPath** — paste your Anthropic CSV or OpenAI usage JSON, get three charts + top-10 table. Single static HTML file (~56KB), zero CDN, zero npm, CSP-enforced "no network".

5 features, deliberately scoped down from advocate proposals after Phase 2 Reality-Checker analysis:
1. Paste bill input (auto-detects Anthropic CSV vs OpenAI JSON)
2. Total spend + per-model bar chart (hand-rolled SVG)
3. Daily distribution line chart (hand-rolled SVG)
4. Top-10 most expensive day×model table (sortable, APG pattern)
5. Empty-state sample data + privacy footer with DevTools verification instruction

Final grade: **B+** (Reality-Checker gate verdict — see `gan-harness/reviews/reality-checker-gate.md`).

---

## The pipeline (12 phases, all executed)

| Phase | Subagents | Output | Time |
|---|---|---|---|
| 0 | (main) | Repo bootstrap | <1m |
| 1 | 4 parallel (Privacy-First / Power-Tool / Team-Analytics / Reality-Checker) → 1 synthesis | Positioning locked: **Privacy-First by elimination** (other 2 violate TOS or scope) | ~3m |
| 2 | 4 parallel (Minimalist / Feature-Rich / Power-User / Reality-Checker) → 1 synthesis | **5 features locked** (Reality-Checker killed schema-impossible features) | ~3m |
| 3 | 2 parallel (/design-consultation + /design-shotgun) | DESIGN.md + Variant C "Curl-output zine" layout | ~2m |
| 4 | 1 gan-planner (architect + ui-designer persona-injected) | spec.md + eval-rubric.md | ~2m |
| 5 | 1 gan-generator (frontend-dev persona) | index.html iter-001 (1511 lines) | ~4m |
| 6 | 4 parallel (gan-evaluator + /design-review + /cso + a11y-auditor) | 4 review files | ~3m |
| 7 | 1 gan-generator | iter-002 fixing all 4 reviews' findings | ~5m |
| 8 | 1 reality-checker (final gate) | **READY · B+ verdict** | ~3m |
| 9 | (skipped — READY in Phase 8) | — | 0m |
| 10 | (main) | Vercel deploy + CSP browser-enforce | ~1m |
| 11 | 4 parallel (HN-veteran / r/programming / dev-Twitter / Reality-Checker) → 1 synthesis | Landing copy refined; RC caught all 3 voices missed the DevTools-Network proof line | ~3m |
| 12 | (main) | This retro + github publish + tag | ~3m |

**Total wall-clock: ~32 min. Total tokens: ~3M.**

---

## Reality-Checker's 4 standout contributions

The devil's advocate role earned its keep at every phase:

| Phase | RC's catch | Impact |
|---|---|---|
| 1 | "**Power-Tool and Team-Analytics violate stated constraints** — single-index.html locked, but Power-Tool needs proxy, Team-Analytics needs backend. Privacy-First wins by elimination, not by argument quality." Plus: "**TAM is 2-5k devs globally**" + "**6 prior Show HN attempts all died**" | Forced honest reframe from "startup pitch" to "craft demo with sunset trigger". |
| 2 | "**Nobody verified the bill-export schema.** Anthropic CSV + OpenAI JSON do NOT include per-request prefixes — kills project-tagging + rules-engine instantly." | Removed 2 features advocates fought for; saved 200+ LOC of dead code. |
| 6 | "**Convergent root cause**: 2 reviewers independently flagged the sample-data $323 outlier as the same math bug — fix it at the source, not the renderer." | Single fix at lines 469-516 resolved 3 visible bugs in one shot. |
| 11 | "**No voice surfaced the DevTools-Network proof.** Phase 1 SYNTHESIS literally said this was the wedge. Every voice gestured at 'view source' (proves code) but none said 'open Network panel' (proves running code)." | Added the missing footer line that converts the privacy claim from "trust me" to "open DevTools and verify in 10 seconds". |

**The pattern**: every Reality-Checker output found a structural blind spot the advocates were too in-stance to notice. None of the catches were "you're wrong about X" — all were "X is the wrong question / wrong frame / wrong scope."

---

## What got killed (and why that's good)

Phase 2 advocate proposals included **13 features** across the 3 advocate positions. After Reality-Checker analysis:

| Killed feature | Reason |
|---|---|
| Project tagging | Schema-impossible (no per-request prefixes in real bills) |
| Auto-tagging from request patterns | Same as above |
| Rules engine (regex match on metadata) | Same as above |
| Saved multi-month sessions | Muddies "paste-and-go" trust message |
| ⌘K palette + keyboard shortcuts | Overscoped for 2-iteration build |
| PNG export | "Viral screenshot loop" framing was PMF-thinking already retired in Phase 1 |
| API-integrated tier | **Anthropic + OpenAI TOS forbid browser-side API keys** |
| Slack budget alerts | Requires backend |
| Multi-user / RBAC | Same |
| Multi-tenant billing | Same |

**5 features shipped. 8 features killed.** Token count: scope discipline > scope ambition.

---

## What each framework uniquely contributed

| Framework | Unique value (couldn't have come from elsewhere) |
|---|---|
| **gan-harness** (planner / generator / evaluator) | The iteration spine. Without it, no audit-trail of why iter-002 differs from iter-001. |
| **gstack `/design-consultation` + `/design-shotgun`** | Locked an opinionated visual stance (Variant C curl-zine) before the generator could drift to "generic dashboard". Phase 3 prevented Phase 5 from being generic. |
| **gstack `/design-review`** | Caught the sample-data math bug at runtime (gan-evaluator caught it at code-read time; both finding it confirms it). |
| **gstack `/cso`** | Verified the privacy commitment was literally true. Actually tested `<img src=x onerror=alert(1)>` paste — didn't pop. Without /cso, "we don't see your data" would be aspirational. |
| **agency-agents `testing-accessibility-auditor`** | Found 3 a11y serious blockers (sortable th role / aria-labelledby IDs / focus-visible color-only). gan-evaluator missed all 3 because a11y isn't its dimension. |
| **agency-agents `testing-reality-checker`** | The devil's advocate. See "4 standout contributions" above. |
| **Vercel** | Made CSP browser-enforce the "no network" promise. Architectural privacy claim → HTTP-header enforced. |

---

## Cost / time vs comparable demos

| Demo | Phases | Subagents | Tokens | Time | Verdict |
|---|---|---|---|---|---|
| Marginalia (gan-harness solo) | 3 | 5 | ~280K | ~5m | 1.00 (probably optimistic) |
| Aqua Blue v2 (4-way combo) | — | 9 | ~810K | ~25m | B+ |
| Aqua Blue v3 (5-way combo, new layout) | — | 12 | ~1.4M | ~40m | B+ |
| Aqua Blue arco (color swap) | — | 7 | ~600K | ~16m | A− |
| **TokenPath (from-zero, 12-phase)** | **12** | **13** | **~3M** | **~32m** | **B+** |

TokenPath cost ~2× v3 because it added Phase 1 + Phase 2 + Phase 11 battles (positioning + scope + copy) on top of the build pipeline. **Every extra battle averted a costly downstream mistake** (Phase 2 alone saved ~5 hours of building features that the schema can't support).

---

## What we'd do differently

1. **Phase 0 audit step missing.** Reality-Checker in Phase 1 noticed "index.html doesn't exist yet" — that's something a Phase 0 sanity check should print. Consider adding a "pre-flight" template to combo-orchestrator.
2. **Schema verification should be Phase 0.5**, not Phase 2 fallout. The Anthropic CSV / OpenAI JSON shapes should have been pasted as fixtures before any positioning debate.
3. **Reality-Checker in Phase 6 review pass was redundant with Phase 8 gate.** Could merge into one RC pass to save ~50K tokens.
4. **Copy battle (Phase 11) was higher-ROI than expected.** RC's "DevTools → Network → 0 requests" line is the single best output of the entire run. Don't skip Phase 11 to save time.

---

## Sunset trigger (Phase 1 commitment)

**Project sunsets gracefully on 2026-06-30 if both**:
1. Show HN launch flops (<100 points), AND
2. Zero organic GitHub stars or forks within 30 days post-launch

If either condition fails to materialize, project is preserved as-is, README updated to "this is a craft demo + frozen artifact, see retrospective for the full from-zero build pipeline".

---

## Try it

- Live: https://tokenpath.vercel.app
- Open DevTools → Network tab → paste anything → confirm zero requests
- View source (⌘⌥U) → the whole tool is one file
- Read this repo's `gan-harness/` directory for the full 12-phase audit trail

Repo: https://github.com/htom78/tokenpath
