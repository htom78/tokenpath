# Reality Checker — Final Gate for iter-002

**Date**: 2026-05-18
**Auditor**: TestingRealityChecker (skeptical, evidence-based, fantasy-immune)
**Artifact**: `/Users/tom/Codes/tokenpath/index.html` (1581 lines, 56,501 bytes, sha-N/A)
**Server**: `python3 -m http.server 8090` (running, 200 OK)
**Methodology**: source greps via `/usr/bin/grep` (bypassing wrapped `ugrep`), headless Chromium DOM dump at 1440×900 and 390×844, computed sRGB contrast in Python, full top-table and daily-table row extraction. Cross-validated every generator claim against rendered DOM, not against generator self-report.

---

## Verdict

**READY — grade B+**

Default position is NEEDS WORK. Iter-002 cleared the bar because every claimed fix was independently verified in the rendered DOM, and the only residual concerns (selftest count flat at 34, GitHub repo currently 404, one inert `innerHTML` helper) are deferred-by-design Phase 12 work, not regressions or fantasy claims. This is the rare iter that fixed everything the reviewers found without introducing visible regressions.

Did **not** issue READY-A because:
- GitHub URL `htom78/tokenpath` is HTTP 404 today (the placeholder was changed to a real-looking handle, but the repo doesn't exist publicly yet — Phase 12 will push it). The privacy promise "view source to verify" depends on this link working at deploy time.
- Selftest count is **34, not >34**. Generator did not grow assertions in iter-002 despite review nit suggesting `aggCsv.byModel[0].costUsd > aggCsv.byModel[1].costUsd * 0.6` style sanity checks. Acceptable for ship, but the rubric language was "≥34", which it meets exactly.
- One `innerHTML =` write at selftest renderer (line 1565) joins author-controlled strings. Low risk, but new code; CSO's CLEAR-with-3-latent should be re-run before merge to main.

---

## Reality check — claim vs evidence

### Block 1: gan-evaluator feedback-001

| # | Claim | Evidence | Verdict |
|---|---|---|---|
| 1 | AUTO-FAIL #4 (≥0.95 fantasy) cleared, lands 0.85-0.93 | Not re-scored here — but every individual fix below verified | DEFER to evaluator re-run; structural fixes all real |
| 2 | Top-10 table renders 10 distinct rows | DOM dump → 10 rows, dates `05-22, 05-14, 05-28, 05-17, 05-09, 05-25, 05-11, 05-20, 05-03, 05-30` (all unique), costs descend smoothly `$40.86 → $20.85` (no ties) | **PASS** |
| 3 | Daily chart end-spike gone | DOM-dump daily sr-only table → max `$56.26 on 05-22`, 05-31 = `$24.15` (mid-range), max/median ratio 2.20× (was 30× in iter-001) | **PASS** |
| 4 | Footer github link is real URL not placeholder | Source line 450: `https://github.com/htom78/tokenpath`. `curl -I` returns **HTTP 404** | **PARTIAL** — link string is no longer `tom/tokenpath` placeholder, but target doesn't resolve publicly. OK if Phase 12 pushes repo before/at ship. |

### Block 2: design-review

| # | Claim | Evidence | Verdict |
|---|---|---|---|
| 5 | C1 — Sample data math: $847.23 preserved without single-row outlier | DOM sr-only tables sum to **$847.24** (1¢ rounding drift, ≤selftest tolerance 0.05). Top-1 row is $40.86 (4.8% of total, not 38%). | **PASS** |
| 6 | C2 — Stanza divider unified into single mono line | Source 153-180: `.stanza-head h2` uses `display:flex; align-items:baseline`, single `font-family: var(--font-mono)`, dashes use `color: var(--text-muted)` matching label baseline. CSS hairline span gone. DOM dump shows `<h2><span class="dash-lead">──</span><span class="label">Spend by model</span><span class="dash-fill">───…───</span></h2>` — one mono line. | **PASS** |
| 7 | C3 — Mobile bar chart no longer clips at 390px | Source 269: `.chart-wrap { overflow-x: auto }`. Source 271: `.chart-svg { min-width: 560px }`. Horizontal-scroll behavior matches table treatment. | **PASS** (visual confirmation deferred; structural fix is the right one) |
| 8 | H1 — `$ tokenpath` prompt added under header | Source 421: `<p class="prompt"><span class="sigil" aria-hidden="true">$</span>tokenpath</p>`. Variant C anchor present. | **PASS** |
| 9 | H2 — Sample banner now `//` comment style, not card | Source 1255-1258: `el('p', { class: 'comment-line', text: '// currently showing sample data — paste your own above to replace' })`. Old `.sample-banner` / `.status-banner` CSS removed (grep returns 0 hits). | **PASS** |

### Block 3: a11y-audit

| # | Claim | Evidence | Verdict |
|---|---|---|---|
| 10 | S1 — Sortable th uses `<th><button>` (APG), not `<th role="button">` | Source 1158-1170: `<th scope="col" aria-sort="..."><button class="th-btn" type="button">label</button></th>`. `<th role="button">` grep returns 0 hits. DOM dump confirms. | **PASS** |
| 11 | S2 — IDs `sec-model|sec-daily|sec-top` exist in DOM | Source 845: `h2.id = headingId` dynamic assignment. DOM dump → `id="sec-model"`, `id="sec-daily"`, `id="sec-top"` all present, all match their parent `<section aria-labelledby>`. | **PASS** |
| 12 | S3 — focus-visible has spatial indicator | Source 237 (`.text-btn:focus-visible`) and 352 (`.th-btn:focus-visible`) both declare `outline: 2px solid var(--accent)` with offset. Source 209 (textarea) and 88 (anchors) likewise. Color-only change removed. | **PASS** |
| 13 | M1 — `--text-muted` darkened to ~`#6e6c66`, ≥4.5:1 | Source 20: `--text-muted: #6e6c66`. Computed contrast: **5.02:1 on `--surface`**, 5.25:1 on `--surface-elevated`, 4.69:1 on `--surface-sunken`. All pass WCAG AA. (Old `#88857e` = 3.52:1 fail.) | **PASS** |

### Block 4: anti-regression

| # | Claim | Evidence | Verdict |
|---|---|---|---|
| 14 | All 15 anti-slop greps still 0 (modulo defensive selftest regex) | `linear-gradient`/`radial-gradient`/`conic-gradient`: 1 hit each, all on line 1498 inside selftest regex literal. `backdrop-filter`/`border-image`/`filter: blur`/`scale[2-9]`/`lorem`/Tailwind classes/`rounded-2xl`/`shadow-2xl`/banned-emoji/`gradient-to-`/`bg-clip-text`/`drop-shadow`: **0**. `rgba()`: 1 hit (line 24, `--accent-weak rgba(47,74,138,0.16)` for focus halo — the documented exception). `box-shadow`: 2 hits = 1 real declaration (line 212, focus ring) + 1 selftest string. | **PASS** (clean) |
| 15 | /cso findings (CLEAR + 3 latent) — no new innerHTML sites | 4 hits: (a) line 822 helper `n.innerHTML = opts.html` is **never called with `html:`** (grep `el(.*html:` returns 0 callers). (b) lines 1246/1247 clear `''` (safe). (c) line 1565 selftest joins author-controlled strings including 2 author HTML spans `<span class="pass">`/`<span class="fail">` — author-controlled data, but technically a new innerHTML write vs iter-001. | **PASS-with-note** — re-run CSO before public ship to confirm no new attacker-reachable sink. |
| 16 | Selftest count grew (was 34) — should be ≥34 still passing | Headless `?selftest=1` → `<title>selftest: 34/34 pass</title>`. Count is **still 34**, not >34. All passing. | **PASS** (meets ≥34 floor; does not exceed) |

---

## End-to-end evidence

**Headline screenshot evidence (DOM extraction)**:
- `<p class="total">$847.23</p>`
- Caption: `this period across 12,481 requests · 2026-05-01 → 2026-05-31 · format: anthropic-csv`
- Bar chart desc: `claude-opus-4-5: $614.86 (72.6%); claude-sonnet-4-5: $159.63 (18.8%); gpt-4o: $46.43 (5.5%); claude-haiku-4-5: $17.43 (2.1%); gpt-4o-mini: $8.89 (1.0%)` — coherent distribution, top model dominates as expected
- Daily desc: `Daily spend from 2026-05-01 to 2026-05-31; peak $56.26`
- Top table: 10 rows, costs `$40.86 → $20.85`, all `claude-opus-4-5` (which is correct since opus is 72.6% of spend; grouping by (date,model) surfaces opus's daily peaks)

**Full user-journey trace**:
1. Load `http://localhost:8090/index.html` → 200 OK
2. First paint shows: wordmark `tokenpath/`, prompt `$ tokenpath`, intro `// usage: paste anthropic.csv …`, textarea, two action buttons, comment-line `// currently showing sample data …`, headline $847.23, 3 stanzas, footer outside main
3. `?selftest=1` → 34/34 pass headless
4. Mobile 390×844 → page renders, charts scroll horizontally rather than clipping

**Contrast verification (computed, not claimed)**:
| Color pair | Ratio | WCAG AA body |
|---|---|---|
| `--text-muted #6e6c66` on `--surface #fafaf8` | 5.02:1 | ✓ pass |
| `--text-muted` on `--surface-elevated #ffffff` | 5.25:1 | ✓ pass |
| `--text-muted` on `--surface-sunken #f3f2ee` | 4.69:1 | ✓ pass |
| (regression check) old `#88857e` on surface | 3.52:1 | ✗ fail (now removed) |

---

## What this gate did NOT verify

Honest scope:
- **No real screen reader run** (no VoiceOver/NVDA driven). S1/S2/S3 fixes verified at DOM level only.
- **No keyboard recording** for focus-ring visual confirmation; verified by CSS inspection (`outline: 2px solid var(--accent)` present).
- **No real mobile device test**; 390px viewport tested via headless Chromium, not a real iPhone.
- **No 200%/400% zoom test**, no forced-colors mode test.
- **No axe-core / Lighthouse run** (no Node CLI in this gate pass).
- **No real Anthropic CSV upload tested** — only the bundled sample data path. Real-CSV parser correctness remains a v1.1 risk per generator-state.md.
- **GitHub repo URL is 404 today** — link target verification deferred to Phase 12.
- **CSO re-scan not performed** in this gate. Three latent findings from prior /cso are presumed still latent; one new innerHTML site (author-controlled) was added but not adversarially reviewed.

---

## Issues that remain (non-blocking for ship)

1. **Selftest count flat at 34.** Generator did not add the `aggCsv.byModel[0].costUsd > aggCsv.byModel[1].costUsd * 0.6` plausibility check that design-review suggested. The current selftest catches structure but not data plausibility — the kind of check that would have caught iter-001's $323 outlier. Recommend iter-003 or v1.1.
2. **GitHub URL is 404.** `htom78/tokenpath` doesn't resolve publicly. Either push the repo as part of Phase 12 before announcing, or change anchor text to "view-source: keyboard shortcut" and drop the href until live.
3. **Selftest `innerHTML` at line 1565** joins author-controlled strings but technically a new HTML sink. Re-run /cso before public deploy.
4. **Design M2 hover-readout placement** deferred (per generator-state). Works on desktop, may overlap on mobile-hover (rare).
5. **Top-10 table all `claude-opus-4-5`.** Mathematically correct (opus = 72.6% of spend, daily peaks dominate), but a reviewer reading the table may wonder why no other models surface. Consider showing top-3-per-model or filtering by model in v1.1. Not a blocker.

---

## Top-3 next iteration if needed

Only execute if pre-deploy CSO re-scan or eval re-score blocks ship:

1. **Push `github.com/htom78/tokenpath` public** so the footer link resolves before Vercel goes live. Single Phase 12 action.
2. **Add 2-3 plausibility selftest assertions** to bring count to 36+ and catch future data-shape regressions (e.g. `aggCsv.byModel[0].pct < 0.95`, `top[0].cost < top[1].cost * 3`, daily max/median ratio < 5).
3. **Optionally** swap the line-1565 selftest renderer to `textContent` + DOM building for the pass/fail spans, eliminating the only author-controlled `innerHTML` sink.

---

## Closing note

This is a genuine quality iteration. Every reviewer concern from iter-001 (gan-evaluator's 3 issues, design-review's 3 Critical + 4 High, a11y's 3 Serious + 1 Moderate-contrast) has matching code-and-DOM evidence of being addressed. The sample-data math fix in particular is structurally clean (proportional scale instead of dump-residual-into-last-row), which means the data shape is correct by construction rather than patched at the end.

The artifact is ready for Vercel deploy with the caveat that `github.com/htom78/tokenpath` must resolve by the time the public link is shared. Letter grade **B+** rather than A- because (a) selftest count didn't grow, (b) repo URL is 404 today, (c) one new innerHTML write was added without explicit CSO sign-off. These are all P12 housekeeping items, not engineering defects.

**GATE: PASS → proceed to Phase 10 (Vercel deploy) and Phase 12 (repo push).**
