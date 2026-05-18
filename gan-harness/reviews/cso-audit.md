# CSO Security Audit — tokenpath iter-001

**Target:** `/Users/tom/Codes/tokenpath/index.html` (single static file, 1511 lines)
**Date:** 2026-05-18
**Mode:** Non-interactive, calibrated scope
**Auditor:** Simulated `/cso` (gstack)

---

## 1. Threat Model (scope calibration)

tokenpath is a single static HTML file served from disk or a static host. It has:

- No backend, no API, no database
- No auth, no sessions, no cookies
- No `fetch` / `XMLHttpRequest` / dynamic `<script>` / `<iframe>` / `<img>` with user data
- No localStorage / sessionStorage / IndexedDB writes
- No external resources except one footer `<a href="github.com/...">`
- Single user-controlled input: a `<textarea>` accepting pasted CSV or JSON

**In-scope categories:**

| Category | Relevance | Why |
|---|---|---|
| XSS (DOM-based) | **CRITICAL** | Paste is the only attack surface |
| Prototype pollution | MEDIUM | `JSON.parse` of user input |
| Data exfiltration | **CRITICAL** | Privacy commitment must be literally true |
| Secret leakage | LOW | Static file, no env |
| Supply chain | N/A | Zero dependencies |
| CSRF / SSRF / auth bypass / SQLi | N/A | No backend |
| Clickjacking | N/A | No sensitive actions |
| LLM prompt injection | N/A | No chat surface |

**Out of scope:** browser-level threats (extensions reading DOM, clipboard sniffers), hosting-layer concerns (TLS, cache headers).

---

## 2. Findings

### F-1 — Latent XSS in selftest output rendering — **LOW (latent)**

- **Where:** `index.html:1495`
- **Code:** `pre.innerHTML = lines.join('\n');`
- **Proof:** `lines` is built from hardcoded `r.name` strings plus `r.reason` (from `e.message` of caught errors). In current selftest fixtures all inputs are hardcoded, so no attacker-controlled data reaches this sink. However:
  - Parser errors include user input verbatim, e.g. `index.html:580` `throw new Error('Bad date "' + dateStr + '" on line ...')`.
  - If a future selftest case ever passes attacker-controlled CSV through `parseAnthropicCsv`, the error message reaches `pre.innerHTML` and executes.
- **Severity rationale:** Selftest runs only on `?selftest=1`. No reflected/stored input today. Pure latent.
- **Fix:** Replace `pre.innerHTML = ...` with DOM construction. Build `<span class="pass">` / `<span class="fail">` nodes and append, using `textContent` for `r.name` and `r.reason`.

### F-2 — `el()` helper exposes an `html` option that could be misused — **LOW (advisory)**

- **Where:** `index.html:760` — `if (opts.html != null) n.innerHTML = opts.html;`
- **Proof:** Currently no caller passes `html:` with user data (I scanned every `el(` call). The option exists but is unused for dynamic content. The risk is a future maintainer reaching for `el('div', { html: someUserValue })`.
- **Fix:** Either delete the `html` option, or rename it to `__dangerousHtml` to make every use a red flag. Add a comment: "callers must never pass user-derived strings here."

### F-3 — No Content-Security-Policy meta tag — **INFORMATIONAL**

- **Where:** `<head>` (lines 3–8)
- **Note:** As defense-in-depth, a CSP would block any future XSS regression from exfiltrating. Because the file uses inline `<script>` and inline `<style>`, a strict CSP needs `'unsafe-inline'` (or hash-based) and `default-src 'none'`. Recommended addition:
  ```html
  <meta http-equiv="Content-Security-Policy"
        content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; img-src 'self' data:; connect-src 'none'; form-action 'none'; base-uri 'none';">
  ```
  `connect-src 'none'` enforces the "no network" promise at the browser level — even a future bug or compromised host injection can't exfil.
- **Severity:** Not a vulnerability today, but the single highest-leverage hardening for a privacy-first app.

### F-4 — `<a>` to GitHub uses `rel="noopener noreferrer"` ✓ — no finding

Already correct (line 431). Combined with `<meta name="referrer" content="no-referrer">` on line 6.

---

## 3. Critical Question: does `<img src=x onerror=alert(1)>` pop an alert?

**Answer: No.**

Trace:

1. User pastes `<img src=x onerror=alert(1)>` into `#paste` textarea.
2. `onPaste` (line 1237) → `parseAny` (line 632) → `detectFormat` returns `'anthropic-csv'` (first char is `<`, not `{` or `[`).
3. `parseAnthropicCsv` (line 552) reads the first line as a header, lowercases it, looks for required columns `date,model,input_tokens,output_tokens,cost_usd`. None present → `throw new Error('Could not parse: expected columns ...')`.
4. Error message contains only hardcoded column names — not the user input.
5. Error rendered via `el('div', { ..., text: state.error, ... })` (line 1179) — `text:` maps to `textContent` (line 759), **not** `innerHTML`.

**Verified safe.** Even the more dangerous variant — pasting a well-formed CSV with `<img src=x onerror=alert(1)>` in the `model` field — flows entirely through `textContent`-based renderers (`lbl.textContent`, `el('td', { text: ... })`, `<title>.textContent`). No `innerHTML` path receives user data.

---

## 4. Privacy Commitment Audit

The footer (lines 427–432) commits to:

> // tokenpath runs entirely in your browser
> // no server. no telemetry. no cdn. no localStorage.
> // close this tab → data is gone.

Code verification:

| Promise | Verified by | Status |
|---|---|---|
| "runs entirely in your browser" | No `fetch`, no `XMLHttpRequest`, no `WebSocket`, no `navigator.sendBeacon`, no dynamic `<script>`, no dynamic `<img>` with user data, no `<iframe>` | ✅ literally true |
| "no server" | No POST targets, no form action | ✅ |
| "no telemetry" | No analytics SDK, no `gtag`, no `plausible`, no `console.log` of user data outside opt-in `?selftest=1` | ✅ |
| "no cdn" | No `<link rel=stylesheet href=...>`, no `@import`, no `<script src=...>`, fonts are local stack with system fallbacks (line 41–42) | ✅ |
| "no localStorage" | grep: `localStorage` and `sessionStorage` only appear inside a selftest assertion that checks they're absent (line 1421–1424). No writes anywhere. | ✅ |
| "close this tab → data is gone" | State is held in module-scope `state` var and DOM. No persistence. | ✅ |

**The code matches the UI commitment exactly.**

---

## 5. Other observations (not findings)

- `Object.create(null)` used for aggregation maps (lines 647, 648, 649, 689) — explicit prototype-pollution defense. Good.
- `JSON.parse` result (line 598) is never spread (`...parsed`) or merged into another object; only specific fields are read by name. Safe from prototype pollution via `__proto__` / `constructor` keys.
- Input bounded: `MAX_ROWS = 100000` (line 567) caps CSV row count → DoS-resistant.
- `Math.random()` (line 970) is used only to generate a clip-path DOM id — not a security context.
- `parseInt(..., 10)` used consistently (radix specified) — no octal surprises.
- No `eval`, no `new Function`, no `setTimeout(string, ...)`, no `setInterval(string, ...)`.

---

## 6. Verdict

**CLEAR — ship.**

- **Blockers:** 0
- **Warnings:** 0
- **Latent / advisory:** 3 (F-1, F-2, F-3) — all defense-in-depth, none exploitable today
- **Privacy commitment:** ✅ code matches UI

Recommended follow-ups for iter-002 (none blocking):

1. F-1: Refactor selftest `pre.innerHTML` to DOM construction (5-line change).
2. F-2: Remove or rename the `html` option in the `el()` helper.
3. F-3: Add a CSP meta tag with `connect-src 'none'` — turns the privacy promise into a browser-enforced guarantee.

For a single-file paste-only client-side tool, this is one of the cleaner attack surfaces possible. The architectural choices (textContent everywhere, `Object.create(null)`, MAX_ROWS cap, no network, no storage) reflect a designer who took the threat model seriously.
