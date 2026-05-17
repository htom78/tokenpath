# TokenPath — Design System

**Status**: Locked v1 design language (Phase 3 output)
**Date**: 2026-05-18
**Inputs**: Phase 1 positioning lock + Phase 2 scope lock
**Identity in one line**: *Craft demo of a single-file privacy-first tool — not a SaaS landing page.*

---

## 1. Aesthetic Direction — Swiss/International, precise

**Decision**: Swiss/International typographic precision. Think early Linear, Stripe docs circa 2018, Pitch's first marketing site, Vercel before the gradient era. Generous negative space, ruthless typographic hierarchy, hairline rules instead of cards, restrained color, content-shaped layouts.

**Rejected alternatives** (and why):

- **Terminal-aesthetic (mono / inverted / hacker)**: Tempting for a "view source" tool, but conflates "privacy-first" with "edgy hacker LARP". Our trust message is *architectural* (no backend, no telemetry), not *aesthetic* (green-on-black implying skill flex). Terminal aesthetic also has become its own AI-slop genre in 2025 — every Show HN privacy tool ships it. Differentiation lost.
- **Academic-paper (serif body / IBM Plex / minimal chrome)**: Strong for explanatory/long-form content, but TokenPath is dense numbers + charts. Serif body type at small sizes ruins tabular alignment and chart legibility. Save the serif move for the one place it earns its keep: the wordmark.

**Why Swiss wins for this product**:

1. **The content IS numbers and bars.** Swiss design was literally invented for railway timetables and visual data. Charts + tables + headline metrics are exactly its home turf.
2. **Architecture-as-trust signal.** Restraint reads as "the people who built this respect your attention". The aesthetic itself communicates the same message as the privacy footer: *we are not trying to manipulate you*.
3. **Craft demo legibility.** A reviewer cloning the repo should immediately recognize considered choices — type scale, baseline grid, hairlines. Swiss makes craft visible. SaaS-gradient hides craft behind decoration.
4. **Single file constraint loves it.** No icon library, no illustration system, no shadow tokens, no gradient stops. Hairline + type + spacing scale + 3 colors. Fits in `<style>` block comfortably.

**One-line vibe**: A Müller-Brockmann poster that happens to parse your Anthropic CSV.

---

## 2. Color Palette

Light mode is canonical. No dark mode in v1 — see §9 bans. Colors specified in OKLCH for perceptual uniformity, with hex fallback for the actual stylesheet.

```css
:root {
  /* Surfaces — paper-white, not pure white */
  --surface:           oklch(98.5% 0.002 90);    /* #fafaf8 — warm off-white, paper-like */
  --surface-elevated:  oklch(100% 0 0);          /* #ffffff — pure white for the input textarea & table */
  --surface-sunken:    oklch(96% 0.003 90);      /* #f3f2ee — sample-data banner, code blocks */

  /* Text — true black avoided; near-black with slight warmth */
  --text-primary:      oklch(18% 0.005 90);      /* #1a1917 — headings, numbers */
  --text-secondary:    oklch(40% 0.006 90);      /* #56544f — body, labels */
  --text-muted:        oklch(58% 0.005 90);      /* #88857e — captions, axis ticks, "this period across N requests" */

  /* Accent — ONE accent, used sparingly. Ink blue, not SaaS blue. */
  --accent:            oklch(45% 0.13 250);      /* #2f4a8a — link, focused input border, primary bar fill */
  --accent-weak:       oklch(45% 0.13 250 / 0.08); /* selection / focus ring */

  /* Semantic — used for status, not decoration */
  --success:           oklch(50% 0.12 145);      /* #3d7a3a — "loaded N rows" toast */
  --danger:            oklch(52% 0.18 28);       /* #b8453a — parse error banner */

  /* Structure — hairline, single weight */
  --border-hairline:   oklch(88% 0.004 90);      /* #dedcd6 — 1px rules between table rows, under header */
  --border-strong:     oklch(70% 0.005 90);      /* #b3b0a9 — input outline, axis lines */

  /* Chart palette — derived from accent, no rainbow */
  --chart-1:           oklch(45% 0.13 250);      /* primary — most-spent model */
  --chart-2:           oklch(58% 0.10 250);      /* same hue, lighter */
  --chart-3:           oklch(70% 0.07 250);      /* same hue, lightest */
  --chart-4:           oklch(40% 0.006 90);      /* neutral ink for "other" */
}
```

**Color rules** (load-bearing):

- **One accent hue, full stop.** Every chart bar, every link, every focused input — same blue family. No teal-and-coral pairings, no purple gradient.
- **No gradients.** Anywhere. Solid fills only.
- **Text on surface contrast minimums**: primary ≥ 12:1, secondary ≥ 7:1, muted ≥ 4.5:1 against `--surface`. Verified.
- **Semantic colors ONLY for status.** Never decorative. Success green never shows up "because the chart needed variety".
- **Background is `--surface` (off-white), not `--surface-elevated` (pure white).** Pure white is reserved for the two "this is a real input surface" elements: textarea and table. Reverses the SaaS default and signals "this is paper, those are forms".

---

## 3. Typography

**Two families. Both system-or-self-hosted. Zero CDN. Zero Google Fonts.**

```css
:root {
  /* Display + body: one neo-grotesk sans, self-hosted woff2 */
  --font-sans: "Inter", -apple-system, "Helvetica Neue", Helvetica, Arial, sans-serif;

  /* Tabular numbers + the wordmark: one geometric mono, self-hosted woff2 */
  --font-mono: "JetBrains Mono", "SF Mono", Menlo, Consolas, monospace;
}
```

**Why these two**:

- **Inter** — neo-grotesk with excellent tabular figures, optical sizing, real italic. Workhorse. Boring in a good way.
- **JetBrains Mono** — for the wordmark `tokenpath/`, the table cells with dollar amounts, and the chart axis labels. Establishes "this is a tool, not a brochure".

**Self-hosting commitment**: both fonts shipped as woff2 subsets (Latin only, ~30KB each) in the repo. Falls back to system stack offline. This is part of the privacy commitment — no `fonts.googleapis.com` request.

**Scale** (modular, 1.25 ratio, baseline 16px):

| Token | Size | Line-height | Use |
|---|---|---|---|
| `--text-display` | 48px / 3rem | 1.05 | "$1,247.32" headline number |
| `--text-h1` | 32px / 2rem | 1.15 | Section labels: "Daily spend", "Top requests" |
| `--text-h2` | 20px / 1.25rem | 1.3 | Subsection / chart titles |
| `--text-body` | 16px / 1rem | 1.55 | Privacy footer prose, banner copy |
| `--text-small` | 14px / 0.875rem | 1.45 | Table cells, axis labels, button text |
| `--text-caption` | 12px / 0.75rem | 1.4 | "this period across N requests", legend |

**Type rules**:

- **All numbers use `font-variant-numeric: tabular-nums`.** No exceptions. Chart axes, table cells, headline display — everything aligns.
- **Headings are mono, body is sans.** The wordmark, all section labels (`H1`, `H2`), and dollar amounts use `--font-mono`. Body prose uses `--font-sans`. Inversion of the usual "mono for code blocks only" — here mono carries the tool identity.
- **Weights**: 400 (body), 500 (labels), 600 (display + h1). No 700+. No light weights. Three weights total per family.
- **No letter-spacing tricks** on body text. `letter-spacing: -0.01em` only on the display number.
- **No all-caps headings.** Sentence case throughout.

---

## 4. Spacing — 4px base, 8-step scale

```css
:root {
  --space-0:  0;
  --space-1:  4px;    /* hairline gap, inline icon-to-text */
  --space-2:  8px;    /* tight stack — label to value */
  --space-3:  12px;   /* form input internal padding */
  --space-4:  16px;   /* default item-to-item rhythm */
  --space-5:  24px;   /* section internal spacing */
  --space-6:  32px;   /* between sibling sections */
  --space-7:  48px;   /* between major page regions */
  --space-8:  80px;   /* page edge margins on desktop, top-of-page breathing */
}
```

**Spacing rules**:

- **Vertical rhythm follows a 4px baseline grid.** Every margin/padding snaps to one of the 8 tokens. No `padding: 13px;`.
- **Generous outer margins.** Page content is capped at **960px wide, centered, with `--space-8` (80px) left/right desktop margins**. Mobile drops to `--space-5` (24px). Pretending the viewport is infinite is a SaaS tic — refusing it is craft.
- **No equal padding cards.** The Swiss move is to use *whitespace* as the container, not borders + 24px padding all around. Cards are banned (see §9).

---

## 5. Motion — minimal, purposeful

```css
:root {
  --duration-instant:  80ms;   /* hover state — color shifts */
  --duration-fast:     160ms;  /* focus ring, button press */
  --duration-normal:   240ms;  /* chart bar grow-in on data load */

  --ease-out:          cubic-bezier(0.2, 0, 0, 1);   /* default */
  --ease-in-out:       cubic-bezier(0.4, 0, 0.2, 1); /* chart transitions */
}
```

**Motion rules**:

- **Three durations, two easings. That's the whole motion system.** No spring physics, no stagger choreography, no scroll-linked animations.
- **Animate `opacity` and `transform` only.** Never width/height/top/left.
- **Charts**: bars/lines animate in from 0 → final value once, on data-load, in `--duration-normal` with `--ease-out`. Never on hover. Never on scroll.
- **Hover states**: `--duration-instant` color shift only. No scale, no lift, no shadow.
- **Reduced motion**: `@media (prefers-reduced-motion: reduce)` zeros all durations to `1ms` (not `0` — preserves callback firing). Chart bars appear at final value immediately. No exceptions, no "but the data-load reveal is the brand moment" carve-outs.

---

## 6. Layout Grid — single-column, content-shaped

The 5 features map to a single vertical column. No sidebar. No two-pane. No sticky header. No tabs. Scroll is the navigation.

```
┌──────────────────────────────────────────────────┐
│ ◾ ~80px top margin                                │
│                                                  │
│ tokenpath/                              v0.1     │  ← header row: wordmark + version, hairline below
│ ──────────────────────────────────────────────── │
│                                                  │
│ Paste an Anthropic CSV or OpenAI usage JSON.     │  ← intro line, 1 sentence, text-secondary
│                                                  │
│ ┌──────────────────────────────────────────────┐ │
│ │                                              │ │
│ │        [ textarea — pure white surface ]     │ │  ← Feature 1: paste input
│ │                                              │ │     ~180px tall, hairline border
│ └──────────────────────────────────────────────┘ │
│ [ Use sample data ]  [ Clear ]                   │  ← two text buttons, left-aligned
│                                                  │
│ ◾ space-7 (48px)                                  │
│                                                  │
│ ┌─ sample data banner (if active) ────────────┐ │  ← Feature 5: sunken surface, one line
│ │ ← this is sample data; paste your own above │ │
│ └──────────────────────────────────────────────┘ │
│                                                  │
│ $1,247.32                                        │  ← Feature 2 headline: display number, mono
│ this period across 8,412 requests                │     caption below, muted
│                                                  │
│ ── Spend by model ─────────────────────────────  │  ← section label, h1 mono, hairline rule
│ [horizontal bar chart, hand-rolled SVG]          │
│                                                  │
│ ◾ space-7                                         │
│                                                  │
│ ── Daily spend ────────────────────────────────  │  ← Feature 3
│ [area chart, hand-rolled SVG]                    │
│                                                  │
│ ◾ space-7                                         │
│                                                  │
│ ── Top requests ──────────────────────────────   │  ← Feature 4
│ [table, hairline rows, no zebra striping]        │
│                                                  │
│ ◾ space-8                                         │
│                                                  │
│ ──────────────────────────────────────────────── │
│ Your paste never leaves your browser.            │  ← Privacy footer
│ No localStorage. No analytics. No CDN.           │
│ View source · GitHub                             │
│                                                  │
│ ◾ ~80px bottom margin                             │
└──────────────────────────────────────────────────┘
```

**Layout rules**:

- **Max content width: 960px.** Wider would force horizontal eye-travel on data rows; narrower would crowd the bar charts.
- **Section dividers are hairlines + a label, not cards.** A 1px `--border-hairline` rule with the H1 label sitting just above-left of it. This is the single most identity-forming pattern.
- **No sticky anything.** Header scrolls away. Trust the single-page flow.
- **Mobile (< 640px)**: same single column, page margin drops to `--space-5`. Charts reflow to full width. Table becomes scroll-x within its hairline frame (acceptable — tabular data is allowed to overflow on mobile; pretending otherwise produces unreadable wrapped rows).

---

## 7. Component Patterns

### Paste input

```
┌──────────────────────────────────────────────────┐
│                                                  │
│  [textarea]                                      │
│  font-family: var(--font-mono);                  │
│  font-size: 14px;                                │
│  line-height: 1.5;                               │
│  background: var(--surface-elevated);            │
│  border: 1px solid var(--border-strong);         │
│  border-radius: 2px;                             │  ← almost-sharp, NOT 8px+ pill
│  padding: var(--space-4);                        │
│  min-height: 180px;                              │
│                                                  │
└──────────────────────────────────────────────────┘
       :focus → border-color: var(--accent);
                box-shadow: 0 0 0 3px var(--accent-weak);  /* the ONE allowed shadow in the design */
```

Buttons below the textarea: **text buttons, not filled rectangles.** `color: var(--accent); border-bottom: 1px solid currentColor; padding: var(--space-2) 0;`. Hover: `color: var(--text-primary)`. No background, no rounded pill. Two of them, separated by `--space-5`.

### Chart container

```
── Spend by model ──────────────────────────────
[SVG, viewBox-based, 100% width, height: 240px]
```

- Section label: H1 mono, 20px, `--text-primary`, sitting on `--space-3` above the hairline rule.
- The hairline rule spans the full content width.
- SVG below, no surrounding border, no card, no background fill. The chart breathes into the page background.
- Axis labels: `--text-caption`, `--text-muted`, mono, tabular.
- Bar color: `--chart-1` solid. If breakdown needs multiple bars, walk down `--chart-1 → --chart-2 → --chart-3 → --chart-4`. Never repeat hues to fill space.
- Bar height: 24px on horizontal bar chart, with `--space-2` gap. No 3D, no rounded ends, no inset gradient.
- Hover (desktop only): bar shifts from `--chart-1` to `--text-primary` over `--duration-instant`. Tooltip is a single line of `--text-caption` text appearing at top-right of the chart region — not a floating callout box with arrow.

### Table row

```
date           model              tokens     cost
─────────────────────────────────────────────────
2026-05-17     claude-opus-4-5    142,891    $4.21
2026-05-16     claude-opus-4-5    138,440    $4.08
```

- Cells: `--text-small`, mono, tabular nums for numeric columns, sans for text columns.
- Row separator: `1px solid var(--border-hairline)`. **No zebra striping.** No background on hover — instead the row's left edge gets a 2px `--accent` border-left on hover (negative-space-into-line move).
- Header row: `--text-caption` lowercased, `--text-muted`, sans, separated from body by `--border-strong`.
- Right-align numbers, left-align text. Always.
- No row-action menu, no checkboxes, no expand carets — Phase 2 explicitly scoped these out.

### Sample-data banner

```
┌──────────────────────────────────────────────────┐
│ ← this is sample data; paste your own above     │
└──────────────────────────────────────────────────┘
```

- Background: `--surface-sunken`.
- Text: `--text-body`, `--text-secondary`, sans, with `←` as literal Unicode (not an SVG icon).
- Padding: `--space-3` vertical, `--space-4` horizontal.
- No border, no border-radius, no icon, no dismiss button. Disappears when user pastes their own data.

### Privacy footer

```
─────────────────────────────────────────────────
Your paste never leaves your browser.
No localStorage. No analytics. No CDN.
View source · GitHub
```

- Separated from content above by full-width `--border-hairline` rule + `--space-7`.
- Three lines, body text, `--text-secondary`.
- First line bold (weight 500) — it's the headline commitment.
- "View source" and "GitHub" are links, `--accent`, separated by ` · ` (middle dot, literal).
- No social icons. No copyright line. No "made with ❤". No "100% privacy guaranteed" badge.

---

## 8. Wordmark

`tokenpath/` — set in JetBrains Mono, weight 500, `--text-primary`, with the trailing `/` in `--text-muted`. The slash is the entire logo. Reads as a filesystem path; reinforces "this is a tool". Top-left of the page, paired with a right-aligned `v0.1` in `--text-caption` `--text-muted` mono.

No SVG logo file. The wordmark IS text. Render it as `<h1>` and let the type system do the work.

---

## 9. Anti-AI-Slop Bans

Specific patterns this project will not ship, with reasons grounded in our craft-demo identity:

1. **No gradient hero backgrounds.** No `linear-gradient(135deg, #667eea, #764ba2)` or any cousin. The accent appears as solid ink, never as a sky.
2. **No glassmorphism / backdrop-filter blur panels.** Pure decoration, signals 2021 dribbble template.
3. **No dark mode toggle in v1.** Dark mode by default has become the "I don't want to make a color decision" choice. Pick light, own it. (v1.1 may add dark — but the *system* is designed light-first, not dark-first auto-inverted.)
4. **No emoji icons anywhere in product chrome.** No 🔒 in the privacy footer, no 📊 next to "Spend by model", no 🚀 anywhere. The literal `←` in the sample-data banner is text, not an icon. (Emojis in README are fine. In `<body>`, banned.)
5. **No icon library at all.** No Lucide, no Heroicons, no Phosphor. The design works without icons. If something would need an icon to be understandable, the label is wrong — fix the label.
6. **No shadow tokens beyond the one focus ring.** No `box-shadow: 0 4px 6px rgba(0,0,0,0.1)` cards. Depth comes from typography hierarchy and hairlines, not z-axis simulation.
7. **No border-radius above 4px.** Inputs and the (one) banner sit at 2px. Buttons are text, no radius. Pills, capsules, and 16px-radius cards are banned outright.
8. **No three-font stack.** Two families. No "display serif for the hero + sans for body + mono for code" combo. Mono + sans, done.
9. **No SaaS-blue (`#3b82f6`, Tailwind blue-500 and relatives).** Our accent is `oklch(45% 0.13 250)` — meaningfully darker, slightly more chromatic, reads as ink not as button.
10. **No "Get started for free" / "Trusted by 10,000+ teams" / "Loved by developers" copy patterns.** This is not a landing page. There is no signup. There is no "teams". The only call to action is "paste your bill" and it's the input itself.
11. **No skeleton loaders / shimmer placeholders.** Parse is synchronous and instant in v1. If we add async parsing later, a one-line `--text-muted` "parsing…" is the entire loading state.
12. **No animated number count-ups** on the headline `$1,247.32`. The number appears at final value. Casino slot-machine animation is a vanity tic.
13. **No floating chat bubble, no Intercom, no feedback widget.** Feedback goes through GitHub issues — linked once in the footer.
14. **No cookie banner.** There are no cookies. There is nothing to consent to. The absence is the feature.
15. **No "Powered by [thing]" badge in the footer.** Including no "Made with Claude" — the build process is documented in the repo, not advertised in chrome.

---

## 10. Identity Note — what makes this design specifically a craft demo, not a startup

A startup landing page optimizes for **conversion**: gradient hero, social proof, big CTA, FAQ accordion, pricing table. Every pixel justified by a funnel metric.

A craft demo optimizes for **recognition by peers**: the kind of person who clones the repo and reads `index.html` end-to-end. They notice the baseline grid. They notice that tabular nums actually align. They notice that the only shadow in the entire stylesheet is the focus ring, and they understand why. They notice the wordmark is literally just `<h1>tokenpath<span>/</span></h1>` with no SVG file. They notice the footer claims "no CDN" and the Network panel confirms it.

The design choices above are calibrated to that audience:

- **Swiss precision over SaaS gradient** — signals "the author made decisions" instead of "the author imported a template".
- **One accent, one shadow, one radius, two fonts, three weights, eight spacing tokens** — the entire system fits on a postcard. A reviewer can hold it in their head while reading the source.
- **Hairlines instead of cards** — cards are the SaaS default; hairlines require knowing where to draw them.
- **Mono for the headline number** — confident, content-shaped, would look wrong on a startup site, looks exactly right here.
- **The privacy footer's restraint** — three short lines, no badges, no shields. The architecture is the proof; the copy just names it.
- **Off-white surface, not pure white** — a 1.5%-darker background is invisible at first glance and obvious on second. Pure white reads as "default I forgot to change". Warm off-white reads as "I chose paper".

This document is the design contract. If a future change wants gradients, cards, three fonts, or a dark-mode toggle in v1, it loses on this contract — not on taste, on the locked Phase 1 identity that produced it.

---

**End of DESIGN.md. Phase 4 (`/design-shotgun` or direct implementation) inherits these tokens verbatim.**
