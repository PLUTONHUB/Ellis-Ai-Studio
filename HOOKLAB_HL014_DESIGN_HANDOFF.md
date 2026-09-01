# HookLab — HL-014 Design QA / Implementation Handoff

**Product:** HookLab · *Know what to post.*
**Visual concept:** THE BRACKET
**Status:** Design authority handoff. Ready for Codex UI implementation.
**Primary viewport:** 390 × 844. Desktop responsive behaviour defined per screen.
**Visual companion:** `design/hooklab/hl014-contact-sheet.html`

---

## 0. Read this first — scope boundaries

This document specifies **how known, server-owned fields render**. It does not define
product semantics.

| Rule | Meaning for implementation |
| --- | --- |
| No invented server data | Every value shown in mocks is **SAMPLE UI CONTENT**. Field names used here refer to states already defined by the backend (`SCORE_ELIGIBLE`, `EXPERIMENT_ONLY`, `INSUFFICIENT_EVIDENCE`, `EARLY`/`GROWING`/`HIGH`). |
| Founder decisions are locked | §17 records ten decisions taken on 2026-09-01. They are settled, not open questions. Do not reopen them during implementation. |
| **SERVER-GATED** means render-only-if-sent | Four presentation elements render **only when the authoritative server read model supplies them**: per-dimension score contributions, per-segment script durations, shot timings, and the production estimate. When absent, the element and its separator are omitted — never a dash, a zero, an inferred value, or a bar with an invented fill. |
| No new semantics | Score, confidence, evidence, citations, experiments and TikTok capabilities keep their existing definitions. This spec only assigns them pixels. |
| Score ≠ Confidence | They never merge into one glyph, one number, one bar, or one colour. See §5.3. |
| No fabricated certainty | No fake score, no fake confidence, no fake percentage, no fake progress bar, no "Best" label. |
| Blocked ≠ Failed | `INSUFFICIENT_EVIDENCE` is a product state rendered in neutral chrome. It never uses error colour. |

Every string in the mocks is placeholder copy. Copy marked **[COPY — needs approval]**
is a language *direction* for the founder to confirm, not final product copy.

---

## 1. Screen inventory

| # | Screen | Route (suggested) | Frame in contact sheet | Priority |
| --- | --- | --- | --- | --- |
| 1 | App shell / navigation | chrome, all routes | ambient in every frame | P0 |
| 2 | Creator onboarding | `/onboarding/:step` | — (spec only, §6.2) | P0 |
| 3 | Creator profile | `/profile` | — (spec only, §6.2) | P0 |
| 4 | Evidence review | `/evidence` | — (spec only, §6.3) | P0 |
| 5 | Today's Opportunities | `/today` | Frame 01 | P0 |
| 6 | Opportunity Card — 4 variants | component | Frames 01, 02, variant strip | P0 |
| 7 | Opportunity Detail | `/opportunity/:id` | Frame 02 | P0 |
| 8 | Why This? | `/opportunity/:id/why` | Frame 03 | P0 |
| 9 | Citation / source detail | `/source/:id` (sheet) | Frame 04 | P0 |
| 10 | Experiment-only detail | `/opportunity/:id` (state) | Frame 05 | P0 |
| 11 | Insufficient-evidence detail | `/opportunity/:id` (state) | Frame 06 | P0 |
| 12 | Build This Post — shell | `/opportunity/:id/build` | Frame 07 | P0 |
| 13 | Hooks | `…/build/hooks` | Frame 07 | P0 |
| 14 | Script | `…/build/script` | Frame 08 | P0 |
| 15 | Shot List | `…/build/shots` | Frame 09 | P0 |
| 16 | Build loading / generation | `…/build` (state) | Frame 10 | P0 |
| 17 | Build failure states | `…/build` (state) | Frame 11 | P0 |
| 18 | Regenerated build / versions | `…/build` (state) | §12.5 + Frame 11 inset | P0 |
| 19 | Light mode — Today | `/today` | Frame 12 | P0 |
| 20 | Light mode — Detail / Why This? | — | §14 rules, Frame 12 | P0 |

---

## 2. Design direction

### 2.1 The one-sentence direction

**An instrument panel for judgement, not a content feed.** HookLab looks like something
that *measured* an answer and is willing to show its work — dense, hairline-ruled, mono
where the machine speaks, near-black and warm so it reads as a tool rather than a
dashboard.

### 2.2 The Bracket carries the argument

The Bracket is not decoration and not a frame around content. It brackets **the verdict** —
the score, or the thing standing in for a score. Its state is the epistemic state:

| Bracket state | Meaning | Where used |
| --- | --- | --- |
| **Solid** | Backed by evidence / history | `SCORE_ELIGIBLE` verdict slot |
| **Dashed** | Hypothesis / experiment | `EXPERIMENT_ONLY` verdict slot |
| **Open** (corner returns only, no connecting stroke) | Not enough evidence to close the frame | `INSUFFICIENT_EVIDENCE` verdict slot |

The **open bracket** is the single most important idea in this handoff. It means status is
carried by *geometry*, not colour — the state is legible in greyscale, at 1×, to a
colour-blind user, and in a screenshot. See §7.

### 2.3 What this design deliberately is not

- Not a SaaS dashboard: no floating equal-weight cards, no KPI tiles, no 24px radii.
- Not TikTok: no gradients, no neon, no rounded-pill everything, no vertical video chrome.
- Not an AI product: no sparkles, no shimmer, no purple/blue gradient, no glassmorphism.
- Not a research paper: claims come first in plain language; sources sit beneath them.
- Not spacious: vertical rhythm is tight. The first opportunity is fully visible in the
  fold and the second one's top edge shows, on 390 × 844.

### 2.4 Two registers, strictly enforced

| Register | Face | Carries |
| --- | --- | --- |
| Human language | **Instrument Sans** | Titles, why-now prose, hypotheses, script body, error explanations |
| Machine language | **JetBrains Mono** | All numerals, all state words, all taxonomy labels (source classes, shot types, hook types), all timestamps, all counts, all field labels |

This is why `TIKTOK · OFFICIAL` and `EXPERIMENT_ONLY` are mono: they are enumerations the
server owns, not things a person wrote. It is a consistent, learnable signal that the user
is looking at a system value rather than generated prose.

---

## 3. Foundations

### 3.1 Colour — dark (default)

```css
:root {
  /* ground */
  --hl-bg:            #0B0B09;  /* LOCKED warm near-black */
  --hl-surface-1:     #131310;  /* cards, raised rows */
  --hl-surface-2:     #1A1A15;  /* sheets, popovers, sticky bars */
  --hl-surface-sunken:#0F0F0D;  /* inputs, frozen metadata wells */

  /* line */
  --hl-border-subtle: #242420;  /* hairlines, card borders */
  --hl-border-strong: #35342E;  /* dividers that must read, empty tracks */

  /* text */
  --hl-text-primary:  #F5F2EA;
  --hl-text-secondary:#A8A296;
  --hl-text-muted:    #8A8377;  /* floor: 4.88:1 on surface-1 */

  /* accent — evidence */
  --hl-signal:        #6BB8F2;  /* LOCKED Signal Blue */
  --hl-signal-bright: #8FCBF7;  /* hover */
  --hl-signal-press:  #4E9FDB;  /* pressed */
  --hl-signal-dim:    rgba(107,184,242,0.12);

  /* accent — hypothesis */
  --hl-ember:         #F2A15A;  /* LOCKED Ember */
  --hl-ember-bright:  #F7B87E;
  --hl-ember-press:   #D9853C;
  --hl-ember-dim:     rgba(242,161,90,0.12);

  /* failure only — never used for EXPERIMENT or INSUFFICIENT_EVIDENCE */
  --hl-fail:          #D9584A;
  --hl-fail-dim:      rgba(217,88,74,0.12);

  --hl-focus:         #8FCBF7;
}
```

### 3.2 Colour — light (true equivalents, not inversions)

Light mode shifts the accent hues **darker**, because a 1.5px `#6BB8F2` stroke disappears
on white and `#6BB8F2` text on white is ~1.9:1. The brand hue is preserved; the value is
re-derived for the ground.

```css
:root[data-theme="light"] {
  --hl-bg:            #FBFAF7;  /* warm off-white — parity with the warm near-black */
  --hl-surface-1:     #FFFFFF;
  --hl-surface-2:     #F4F2EC;
  --hl-surface-sunken:#F1EEE6;

  --hl-border-subtle: #E5E1D8;
  --hl-border-strong: #CFC9BC;

  --hl-text-primary:  #0B0B09;  /* the locked near-black becomes the ink */
  --hl-text-secondary:#4A453D;
  --hl-text-muted:    #6E675C;  /* 5.6:1 on white */

  --hl-signal:        #1E6FA8;  /* Signal Blue Deep — text/icons, 5.39:1 on white */
  --hl-signal-stroke: #2E86C4;  /* Signal Blue Mid — 1.5px strokes, 3.89:1 */
  --hl-signal-bright: #17587F;
  --hl-signal-press:  #114A6C;
  --hl-signal-dim:    rgba(30,111,168,0.09);

  --hl-ember:         #A85B18;  /* Ember Deep — text, 5.07:1 on white */
  --hl-ember-stroke:  #C77A2E;  /* Ember Mid — 1.5px strokes, 3.37:1 */
  --hl-ember-bright:  #8C4A11;
  --hl-ember-press:   #743D0D;
  --hl-ember-dim:     rgba(168,91,24,0.09);

  --hl-fail:          #A8341F;
  --hl-fail-dim:      rgba(168,52,31,0.09);

  --hl-focus:         #1E6FA8;
}
```

In dark mode `--hl-signal-stroke` and `--hl-ember-stroke` alias to `--hl-signal` and
`--hl-ember` respectively, so component CSS references only the `-stroke` tokens for
bracket geometry and only the base tokens for text. **One component ruleset, two themes.**

### 3.3 Typography

Faces: **Instrument Sans** (400 / 500 / 600), **JetBrains Mono** (400 / 500).
Both self-hosted as woff2, `font-display: swap`, with `ui-sans-serif` /
`ui-monospace` fallback stacks declared.

| Token | Face / weight | Size / line-height | Tracking | Use |
| --- | --- | --- | --- | --- |
| `--t-score-xl` | Mono 500 | 44 / 44 | −0.02em | Detail verdict numeral |
| `--t-score-l` | Mono 500 | 40 / 40 | −0.02em | Lead card numeral |
| `--t-score-m` | Mono 500 | 28 / 28 | −0.02em | Row card numeral, desktop compact |
| `--t-title-l` | Sans 600 | 24 / 29 | −0.015em | Screen + detail titles |
| `--t-title-m` | Sans 600 | 17 / 22 | −0.01em | Card titles, sheet titles |
| `--t-title-s` | Sans 600 | 15 / 20 | 0 | Section headers, block titles |
| `--t-hook` | Sans 500 | 18 / 25 | −0.005em | Hook variant text |
| `--t-script` | Sans 400 | 16 / 26 | 0 | Script body (read-aloud measure) |
| `--t-body` | Sans 400 | 15 / 22 | 0 | Why-now prose, descriptions |
| `--t-body-s` | Sans 400 | 13 / 19 | 0 | Secondary prose, delivery notes |
| `--t-metric` | Mono 500 | 13 / 16 | 0 | Inline numerals, durations, counts |
| `--t-label` | Mono 500 | 11 / 14 | 0.12em, uppercase | Source classes, shot types, field labels |
| `--t-label-xs` | Mono 500 | 10 / 12 | 0.14em, uppercase | Eyebrows, chips, `SCORE`, step index |

Rules:
- All mono numerals: `font-variant-numeric: tabular-nums;`
- All uppercase mono: `text-transform: uppercase` in CSS, **never** in the string, so
  screen readers get the natural casing.
- Titles get `text-wrap: balance`. Prose measure caps at 62ch on desktop.
- Type never scales below these sizes on mobile — 390 is the design width, not a
  compressed variant.

### 3.4 Space — reuse the existing 4 / 8 scale

```
--space-1: 4    --space-2: 8    --space-3: 12   --space-4: 16
--space-5: 24   --space-6: 32   --space-7: 48   --space-8: 64
```
Mobile gutter `16px`. Desktop gutter `24px`. Nothing off-scale except the bracket
geometry in §7, which is defined in absolute values because it is a mark, not layout.

### 3.5 Radius

```
--radius-xs: 4     chips, state pills, checkboxes
--radius-sm: 6     small buttons, inputs
--radius-md: 10    cards, sheets, error blocks, hook blocks
--radius-lg: 16    bottom-sheet top corners only
```
`--radius-md: 10` is the ceiling for content containers. **The Bracket never rounds** at
any size (§7.3). Hairline-separated list rows carry no radius at all.

### 3.6 Motion

```
--ease-out:    cubic-bezier(0.16, 1, 0.3, 1)
--ease-in-out: cubic-bezier(0.65, 0, 0.35, 1)
--dur-fast: 140ms   /* state changes: hover, press, chip toggle */
--dur:      240ms   /* sheet content, cross-fades, expand/collapse */
--dur-sheet:320ms   /* bottom sheet enter */
--dur-scan: 1200ms  /* the scan loop, §13.2 */
```
Every motion rule has a `prefers-reduced-motion: reduce` branch (§13.4).

---

## 4. App shell / navigation

### 4.1 Mobile (390 × 844)

**Top bar** — height `52px`, `background: var(--hl-surface-1)`, `border-bottom: 1px solid
var(--hl-border-subtle)`, sticky, `padding: 0 16px`.

| Slot | Content | Spec |
| --- | --- | --- |
| Left | Screen title, or a back control on pushed routes | Title `--t-title-m`. Back = 44 × 44 hit area, 20px chevron, 1.5px stroke, `--hl-text-primary` |
| Right | Context metric | `--t-label-xs`, `--hl-text-muted` |

On the Opportunity Detail, once the verdict block scrolls past, the top bar cross-fades in
a compact `SCORE 82` in `--t-metric` on the right (240ms). No other bar changes on scroll.

**Bottom tab bar** — height `56px` + `env(safe-area-inset-bottom)`,
`background: var(--hl-surface-1)`, `border-top: 1px solid var(--hl-border-subtle)`.
Four items, each `flex: 1`, minimum tap target `72 × 56` (exceeds the 44px floor):

`TODAY` · `EVIDENCE` · `BUILDS` · `PROFILE`

- Icon 20px, 1.5px stroke, square terminals and mitred joins (matches bracket language —
  no rounded caps anywhere in the icon set).
- Label `--t-label-xs` beneath, 4px gap.
- Inactive: icon + label `--hl-text-muted`.
- Active: icon + label `--hl-text-primary`, **plus corner ticks** — see §7.5. This is the
  only place other than the verdict slot where bracket geometry appears.
- Active state is never colour-only: the label goes from muted to primary weight, and the
  corner ticks appear. `aria-current="page"` on the active item.

**Sticky action bar** (Detail, Build) — sits above the tab bar,
`background: var(--hl-surface-2)`, `border-top: 1px solid var(--hl-border-subtle)`,
`padding: 12px 16px`, primary button 48px tall, full width.
On screens with a sticky action bar the tab bar is **hidden** (Build is a focused task
flow); the top bar back control is the exit.

### 4.2 Desktop (≥ 1024)

- **Left rail** `232px` fixed: wordmark block (56px tall), then vertical nav items 44px
  tall, icon + label, 12px gap, 16px horizontal padding. Active item takes the same corner
  ticks, rotated to hug the row.
- **Content column** max-width `720px`, gutter `24px`, left-aligned in the remaining space
  with `min(720px, …)` — not centred in the viewport, so it sits in a consistent optical
  position as the detail pane opens.
- **Detail pane** at ≥ 1024: Today becomes master/detail. Selecting an opportunity opens a
  `480px` right pane (`border-left: 1px solid var(--hl-border-subtle)`,
  `background: var(--hl-surface-1)`), no route push, no modal. Why This? and Build take
  over the pane rather than the whole window.
- At ≥ 1440: content `760px`, detail pane `560px`.
- Below 1024 the pane collapses and everything is a pushed route — identical to mobile.
- Sticky bottom action bars become **in-pane** footers at ≥ 1024, pinned to the pane, not
  the viewport.

### 4.3 Breakpoints

```
mobile        0 – 767     single column, tab bar, pushed routes, sheets
tablet      768 – 1023    single column max 640px centred, tab bar retained
desktop    1024 – 1439    left rail 232, content 720, detail pane 480
wide        1440+         left rail 232, content 760, detail pane 560
```

---

## 5. Today's Opportunities

### 5.1 The job of this screen

Two questions, answered in that order, above the fold:

1. **What should I post?** → the lead opportunity, at larger scale than everything else.
2. **Why is it worth considering?** → its Why-Now preview and evidence count, visible
   without tapping.

### 5.2 Vertical hierarchy (390 × 844)

| y | Block | Height | Notes |
| --- | --- | --- | --- |
| 0 | Top bar — `Today` + `5 OPPORTUNITIES` | 52 | |
| 52 | Context line — `TUE 30 AUG · UPDATED 07:02` | 28 | `--t-label-xs`, muted, 16px gutters |
| 80 | **Lead card** | ~232 | Raised. `--t-score-l` numeral. Why-Now clamped to 3 lines. Full-width CTA. |
| 312 | Section rule — `ALSO WORTH CONSIDERING` | 32 | Hairline with the mono label sitting on it, left-aligned |
| 344 | Row card ×2 | 116 ea | Flush to the ground, hairline-separated |
| 576 | Section rule — `WORTH TESTING` | 32 | Rule is **dashed**, label in Ember |
| 608 | Experiment row card | 116 | |
| 724 | Section rule — `NOT ENOUGH EVIDENCE YET` | 32 | |
| 756 | Collapsed summary row | 44 | `2 OPPORTUNITIES · TAP TO REVIEW` — expands in place |
| 800 | (tab bar) | 56 | |

The first card is fully visible and the second card's top edge is in the fold. **Density is
a feature.** No hero, no greeting, no empty-state illustration, no whitespace band between
sections — sections are separated by a 1px rule with the label sitting on it.

### 5.3 Ordering and grouping

Rendering order is driven by state, then by server rank:

1. `SCORE_ELIGIBLE`, server rank order — first one is the **lead** treatment.
2. `EXPERIMENT_ONLY`, under a **dashed** section rule with an Ember label.
3. `INSUFFICIENT_EVIDENCE`, collapsed to one summary row by default.

Confidence never reorders the list and never appears as a sort key in the UI. Whether
confidence participates in server rank is a backend concern — the UI must not imply it.

### 5.4 Section rule component

```
height 32px · display flex · align-items center · gap 12px
label   --t-label-xs, --hl-text-muted (Ember for WORTH TESTING)
rule    flex:1 · height 1px · background var(--hl-border-subtle)
        WORTH TESTING: border-top 1px dashed, 4px/4px, Ember at 45%
```

### 5.5 Empty / edge states

| Condition | Treatment |
| --- | --- |
| No opportunities at all | Mono `NO OPPORTUNITIES TODAY` + one sans line **[COPY — needs approval]** "Nothing cleared the evidence bar today. Check back after your next post." No illustration. |
| Only `EXPERIMENT_ONLY` available | `WORTH TESTING` becomes the first section; no "also worth considering" rule renders. Do not fabricate a lead card from an experiment. |
| Only `INSUFFICIENT_EVIDENCE` | The group renders **expanded**, not collapsed, so the user sees what is missing. |
| Loading | 3 row-card skeletons (§13.3). No lead-card skeleton — do not imply a lead that may not exist. |

### 5.6 Desktop

Same order and same density. Rows become 96px (numeral drops to `--t-score-m`), the lead
card keeps `--t-score-l`. Selected row gets `background: var(--hl-surface-1)` and a 2px
`--hl-signal` left rule; the detail pane opens at right.

---

## 6. Secondary P0 screens

### 6.1 Creator onboarding

Four steps, one decision per screen, mono step counter `01 / 04` top-right in
`--t-label-xs`. **No progress bar and no percentage** — the counter is the whole indicator.

| Step | Screen | Notes |
| --- | --- | --- |
| 01 | Connect TikTok | Primary button `Connect TikTok`, secondary text button `Continue without connecting`. Beneath: a `WHAT HOOKLAB READS` mono label and a plain-language list of exactly what is read. Content of that list is **server/legal-owned — do not invent**. |
| 02 | Topics | Chip multi-select. Chips 36px tall, `--radius-xs`, `--t-label`, 44px hit area via 4px vertical padding on the tap wrapper. Selected: `--hl-signal-dim` fill + 1px `--hl-signal` border + primary text. Selection is never colour-only — selected chips also gain a 500 weight and a leading 8×8 filled square. |
| 03 | Production constraints | What the creator can actually film. Feeds the production estimate on cards. Same chip pattern. |
| 04 | Goals | Server-owned enumeration. Single-select list rows, 56px, radio affordance 20px square (not circle). |

Bottom sticky bar per step: `Back` (ghost) + `Continue` (primary, 48px). `Continue`
disabled state per §11.6 when a required selection is missing.

**Cold-start honesty block** — appears on the last step and on the profile:
mono `CONFIDENCE  EARLY` + **[COPY — needs approval]** "Scores start at early confidence
and sharpen as your account data accumulates." No promise of a timeline.

### 6.2 Creator profile

Sectioned settings list. Section header = `--t-label`, muted, 32px row, hairline beneath.
Rows 56px, `border-bottom: 1px solid var(--hl-border-subtle)`, label left in
`--t-body`, value right in `--t-metric` or `--t-label`, 16px chevron where the row pushes.

Sections in order: **Account** · **Connected sources** · **Topics** ·
**Production constraints** · **Appearance** · **Data**.

`Connected sources` rows show a mono status word — `CONNECTED`, `NOT CONNECTED`,
`NEEDS REAUTH` — plus a 8×8 square marker (filled / hollow / dashed). Never a coloured dot
alone. Status colour is Signal Blue for connected, muted for not connected, Ember for
needs-reauth. **Do not invent states beyond what the server reports.**

`Appearance` offers `SYSTEM · DARK · LIGHT` as a 3-segment control, 36px tall, mono labels.

### 6.3 Evidence review

The ledger screen. Reuses the source-group components from Why This? (§9) so there is one
implementation.

```
Top bar        EVIDENCE
Context line   12 SOURCES · 4 CLASSES · LAST VERIFIED 2026-08-29
Filter row     horizontally scrolling class chips, 32px tall, 44px hit area,
               first chip ALL. Overflow scrolls; no wrap, no fade-out gradient —
               a 1px right-edge rule indicates more.
Groups         one per source class, in the locked order of §9.2
Bottom group   MISSING EVIDENCE — always last, always present when non-empty
```

Each source row: 64px, name `--t-body-s` (2-line clamp), publisher + date line
`--t-label-xs` muted, chevron right. Tapping opens Citation Detail (§10).

**Evidence review is read-only in P0** (founder decision, §17 Q8). Rows open Citation
Detail; nothing on this screen mutates the evidence base.

A trailing 44 × 44 toggle with mono `ON` / `OFF` and a filled/hollow 12px square is
specified **only** for the case where the authoritative backend *already* exposes persisted
per-source inclusion. **Client-only source toggles are prohibited** — a control that appears
to exclude a source but does not persist would misrepresent what HookLab scored against.
If in doubt, ship read-only.

---

## 7. THE BRACKET — implementation spec

### 7.1 Geometry

The Bracket is a left-hand bracket: a vertical stroke with two horizontal returns at top
and bottom, pointing right, into the content it brackets.

```
┌──          ← top return, length R
│            ← vertical stroke, height H
│
└──          ← bottom return, length R
```

| Property | Mobile (390) | Desktop (≥1024) | Detail header |
| --- | --- | --- | --- |
| Stroke weight `W` | **1.5px** | 1.5px | **2px** |
| Return length `R` | **10px** | 12px | 14px |
| Vertical height `H` | **56px** (card) | 56px | **72px** |
| Gap to content `G` | **12px** | 16px | 16px |
| Total reserved width | `W + G` = 13.5px | 17.5px | 18px |

`H` always equals the height of the verdict block it brackets — it is measured from the
top of the `SCORE` eyebrow to the baseline box of the numeral. Implement with
`align-self: stretch` on the bracket element inside a flex row, **not** a hard-coded
height, so it stays correct when the eyebrow wraps.

### 7.2 Implementation

Use borders on a single element — no SVG, no pseudo-element stacking, no background image.

```css
.hl-bracket {
  width: 10px;                       /* = R */
  align-self: stretch;               /* = H */
  border-left:   1.5px solid var(--hl-bracket-color);
  border-top:    1.5px solid var(--hl-bracket-color);
  border-bottom: 1.5px solid var(--hl-bracket-color);
  border-right: 0;
  border-radius: 0;                  /* never rounds */
  margin-right: 12px;                /* = G */
  flex: none;
}
```

### 7.3 Corner behaviour

**Square mitre. Always. `border-radius: 0` at every size, in every state, in both themes.**
This is the single non-negotiable geometric rule of the identity: the whole UI is allowed
10px radii, and the Bracket is the one thing that is not. That contrast is what makes the
mark read as a mark.

### 7.4 The three states

**Solid** — `SCORE_ELIGIBLE`
```css
--hl-bracket-color: var(--hl-signal-stroke);
border-style: solid;
```

**Dashed** — `EXPERIMENT_ONLY`
```css
--hl-bracket-color: var(--hl-ember-stroke);
border-style: dashed;
/* Dash rhythm: 4px dash / 4px gap. */
```
Browsers do not let you set dash phase on borders, and the default dash rendering can land
a gap on a corner, which reads as a rendering bug. **Required:** implement the dashed
bracket as an inline SVG with an explicit `stroke-dasharray="4 4"` on a single `path`
starting at the top-return's outer end, so the dash sequence begins at a corner and both
corners land on a dash.

```html
<svg class="hl-bracket hl-bracket--dashed" width="10" height="56"
     viewBox="0 0 10 56" fill="none" aria-hidden="true" focusable="false">
  <path d="M10 0.75 H0.75 V55.25 H10" stroke="var(--hl-ember-stroke)"
        stroke-width="1.5" stroke-dasharray="4 4" stroke-linecap="butt"/>
</svg>
```
(Height is set by the wrapper; use `preserveAspectRatio="none"` with a 100%-height wrapper,
or render at the measured height.)

**Open** — `INSUFFICIENT_EVIDENCE`
The returns are drawn; the connecting vertical stroke is **absent**. The bracket cannot
close because the evidence does not close.
```html
<svg class="hl-bracket hl-bracket--open" width="10" height="56" fill="none" aria-hidden="true">
  <path d="M10 0.75 H0.75 V12" stroke="var(--hl-border-strong)" stroke-width="1.5"/>
  <path d="M0.75 44 V55.25 H10"  stroke="var(--hl-border-strong)" stroke-width="1.5"/>
</svg>
```
Corner segment length is `11.25px` at `H = 56` — i.e. the stroke extends **20% of `H`**
from each corner, leaving a 60% gap. Scale that ratio, not the absolute value.
Colour is `--hl-border-strong` — **neutral, never Ember, never red.** Insufficient evidence
is not an experiment and is not a failure.

### 7.5 The nav corner-tick variant

The only other permitted use. Two 6px L-shaped ticks hugging the icon's top-left and
bottom-right corners, `1.5px`, `--hl-text-primary`, offset 4px from the icon box. No
vertical stroke. This is a *fragment* of the Bracket, and reading it as "the same mark,
quieter" is the intent.

### 7.6 Where the Bracket may and may not appear

**Permitted — this list is exhaustive:**
1. The Opportunity Card verdict slot (all four variants).
2. The Opportunity Detail verdict header.
3. The active bottom-tab / left-rail item (corner ticks only, §7.5).

**Forbidden:** buttons, inputs, chips, modals, sheets, list rows, section headers, empty
states, loading states, error blocks, avatars, the logo lockup repeated as an ornament,
and anywhere it would appear more than once in a single viewport-height of scroll outside
the opportunity list.

> Codex: if a design question ever resolves to "add a bracket here," the answer is no
> unless it is one of the three above.

### 7.7 Dashed-as-hypothesis beyond the Bracket

The **dashed = hypothesis** encoding is a system-wide language and is allowed on non-bracket
elements: the `WORTH TESTING` section rule, the experiment Variant block border, the
experiment primary button border, and the blocked-dimension track fill. It is *not* a
bracket in those places and must not acquire returns.

### 7.8 Theme behaviour

| | Dark | Light |
| --- | --- | --- |
| Solid | `#6BB8F2` @ 1.5px | `#2E86C4` @ 1.5px (3.89:1) |
| Dashed | `#F2A15A` @ 1.5px | `#C77A2E` @ 1.5px (3.37:1) |
| Open | `#35342E` @ 1.5px | `#CFC9BC` @ 1.5px |

The open bracket in light mode is the one case to QA closely: on `#FFFFFF` at 1.5px,
`#CFC9BC` sits at ~1.9:1 and reads as *deliberately faint*, which is correct — but it must
still be visible. If it disappears on a real device, step it to `#BCB4A4`. **Flagged for
device QA.**

### 7.9 Reduced-motion / print

The Bracket never animates except in the build loader's one-time draw-on (§13.2), which is
disabled under `prefers-reduced-motion`. In print / screenshot contexts it renders
identically — geometry, not effect.

---

## 8. Opportunity Card — the signature component

### 8.1 Anatomy

```
┌─────────────────────────────────────────────────────────┐
│  ┌──                                                    │
│  │  SCORE      Why your first 3 seconds are             │  ← verdict slot + title block
│  │   82        losing half your viewers                 │
│  └──           EDUCATIONAL · TALKING HEAD               │
│  ───────────────────────────────────────────────────    │  ← hairline
│  WHY NOW                                                │
│  Your last two explainer posts held 41% longer than     │  ← why-now preview
│  your account average, and this topic is peaking.       │
│  ───────────────────────────────────────────────────    │  ← hairline
│  ▪▪▪ HIGH   ·   4 SOURCES   ·   ~25 MIN      Open →     │  ← meta row + CTA
└─────────────────────────────────────────────────────────┘
```

### 8.2 Two densities, one component

| | `lead` | `row` |
| --- | --- | --- |
| Used for | Rank-1 `SCORE_ELIGIBLE` on Today | Everything else in the list |
| Surface | `--hl-surface-1`, `1px solid --hl-border-subtle`, `--radius-md` | Transparent, flush to ground |
| Separator | — | `border-bottom: 1px solid var(--hl-border-subtle)` |
| Padding | `16px 16px 12px` | `16px 16px 14px` (no horizontal card inset — gutter only) |
| Numeral | `--t-score-l` (40) | `--t-score-m` (28) |
| Bracket `H` | 56 | 44 |
| Why-Now | 3-line clamp | 2-line clamp |
| Meta row | present | present |
| CTA | full-width 44px button beneath meta row | inline text CTA at meta-row right |
| Height | ~232px | ~116px |

`row` deliberately has **no border and no radius**. A list of eight bordered rounded cards
is the generic SaaS look this product is avoiding; hairline separation is denser and reads
as a ledger. The single raised `lead` card is what makes rank-1 unmistakable.

### 8.3 Slot specifications

**Verdict slot** — fixed width `76px` (bracket 10 + gap 12 + 54 content). Fixed, not
intrinsic, so every title in the list starts on the same x regardless of whether the score
is 2 or 3 digits or the state has no score at all. This alignment is what makes the list
scan.

| Element | Spec |
| --- | --- |
| Eyebrow | `--t-label-xs`, `--hl-text-muted`, text `SCORE` / `EXPERIMENT` / `NO SCORE` |
| Gap | 4px |
| Value | `--t-score-l` / `--t-score-m`, `--hl-text-primary`, `tabular-nums`. Integer 0–100, no `%`, no `/100`, no decimals. |
| Bracket | §7, `align-self: stretch` |

**Title block** — `flex: 1`, `min-width: 0`.

| Element | Spec |
| --- | --- |
| Title | `--t-title-m`, `--hl-text-primary`, `-webkit-line-clamp: 2`, `text-wrap: balance` off (clamped text should not balance) |
| Gap | 6px |
| Topic · format | `--t-label`, `--hl-text-muted`, separator ` · ` with 6px of tracking-driven space either side. Both values are server enumerations → mono. |

**Why-Now preview**

| Element | Spec |
| --- | --- |
| Eyebrow | `--t-label-xs`, `--hl-text-muted`, text `WHY NOW`, 6px bottom gap |
| Body | `--t-body-s` (13/19), `--hl-text-secondary`, 2–3 line clamp |
| Truncation | CSS clamp with a real ellipsis, no "…read more" link — the whole card opens the detail |

**Meta row** — 20px tall, `display: flex; align-items: center; gap: 10px`, items separated
by a `·` in `--hl-text-muted`.

1. **Confidence** — see §8.4.
2. **Source indicator** — `4 SOURCES` in `--t-label`, `--hl-text-muted`. Preceded by an
   optional 40 × 3px **source ledger bar**: segments proportional to source-class counts,
   1px gaps, colours per §9.3. The bar is supplementary only — the count text always
   carries the information. **Ship v1 without the bar if it costs time.**
3. **Production estimate** — `~25 MIN` in `--t-label`, `--hl-text-muted`. **SERVER-GATED and
   optional** (founder decision, §17 Q10): renders only when `estimatedProductionMinutes` is
   present. When it is absent the item **and its leading separator** are removed from the
   meta row entirely — never a dash, never a zero, never a client-inferred estimate, never a
   placeholder. The row simply has one fewer item.

**CTA**

| Variant | Label | Treatment |
| --- | --- | --- |
| A / B (`SCORE_ELIGIBLE`) | `Open` | `lead`: 44px full-width, 1px `--hl-signal` border, transparent fill, `--hl-signal` text, `--radius-sm`. `row`: inline text + 12px chevron, `--hl-signal`, 44px hit area. |
| C (`EXPERIMENT_ONLY`) | `Open experiment` | Same shape, Ember, **1.5px dashed** border on `lead`. |
| D (`INSUFFICIENT_EVIDENCE`) | `See what's missing` | Same shape, `--hl-border-strong` border, `--hl-text-secondary` text. |

The whole card is also a single tap target that opens the detail; the CTA is an explicit
affordance inside it, not a second destination. Implement as one `<a>`/`<button>` wrapping
the card with the CTA rendered as a visual child (not a nested interactive element).

### 8.4 Score and Confidence stay separate — enforcement rules

| Rule | Why |
| --- | --- |
| They live on different axes: score in the verdict slot at top-left, confidence in the meta row at the bottom. They never touch. | Physical separation is the clearest signal that they are different quantities. |
| Confidence is **never** a number, a percentage, or a bar with a fill fraction that could be read as a second score. | It is a 3-state enumeration; render it as one. |
| The score numeral is **never** tinted by confidence. It is always `--hl-text-primary`. | Colouring the score by confidence merges the two. |
| Confidence is never a suffix, never `82 (HIGH)`, never `82 · HIGH` on one line. | Same reason. |
| No combined phrase — no "confidence-adjusted score", no "82% sure". | Not a server concept. |

**Confidence indicator component**

```
Three segments · each 8 × 2px · 3px gap · total width 30px
filled   background var(--hl-signal)      (light: var(--hl-signal))
empty    background var(--hl-border-strong)
+ 8px gap + word in --t-label, --hl-text-secondary
EARLY = 1 filled · GROWING = 2 · HIGH = 3
```
The word is always rendered — the segments alone are never the only signal, satisfying the
non-colour-only requirement. `aria-label="Confidence: growing, 2 of 3"`.

**The confidence enumeration is locked** (founder decision, §17 Q9). `EARLY`, `GROWING` and
`HIGH` are the only confidence labels in P0. Do not add, rename, abbreviate or derive a
fourth value.

**Absent confidence is genuinely absent, and is never coerced into `EARLY`.** Where the
server supplies no confidence — `EXPERIMENT_ONLY`, `INSUFFICIENT_EVIDENCE`, or any other
case — render `CONFIDENCE  NOT AVAILABLE` (or the server-owned presentation value for
absence, if one is supplied) in `--t-label`, `--hl-text-muted`, with all three segments empty
and outlined `1px dashed var(--hl-border-strong)`.

Rendering `EARLY` for unknown would be the single most damaging misstatement this UI could
make: it would claim weak evidence exists where none does, in the exact component the
product's credibility rests on. Treat a null confidence reaching the `EARLY` branch as a
bug, not a fallback.

### 8.5 The four variants

#### A — `SCORE_ELIGIBLE` / `HIGH`
- Bracket: **solid**, Signal Blue.
- Verdict: `SCORE` / `82`.
- Meta: `▪▪▪ HIGH · 4 SOURCES · ~25 MIN`.
- CTA: `Open`.
- No state chip. The score's presence is the state.

#### B — `SCORE_ELIGIBLE` / `EARLY` (cold start)
- Bracket: **solid**, Signal Blue — identical to A. Confidence does not change bracket
  state, because the score *is* evidence-eligible; only its stability is early.
- Verdict: `SCORE` / `61`.
- Meta: `▪▫▫ EARLY · 2 SOURCES · ~15 MIN`.
- **Adds one cold-start line** between the Why-Now block and the meta row:
  `--t-label-xs`, `--hl-text-muted`, **[COPY — needs approval]**
  `EARLY CONFIDENCE — BASED ON 2 OF YOUR POSTS`.
  Render only when the server supplies the underlying count. Do not invent it.
- CTA: `Open`.

#### C — `EXPERIMENT_ONLY`
- Bracket: **dashed**, Ember.
- Verdict slot: eyebrow `EXPERIMENT`, and where the numeral would be, the word
  `TEST` in `--t-score-m` mono, `--hl-ember`. **Not a number. Not a dash. Not blank.**
  Locked by founder decision (§17 Q2): the word `TEST` in Ember mono, no glyph substitute,
  and nothing score-like in that slot.
- Title, topic/format unchanged.
- Why-Now eyebrow changes to `HYPOTHESIS`; body is the hypothesis text.
- Meta: `CONFIDENCE NOT AVAILABLE · 1 SOURCE · ~20 MIN`.
- CTA: `Open experiment`, Ember, dashed border on `lead`.
- Tone: intentional and useful. **No warning triangle, no amber "caution" semantics, no
  reduced opacity.** The card is at full contrast — it is a real recommendation, just a
  different kind.

#### D — `INSUFFICIENT_EVIDENCE`
- Bracket: **open**, neutral `--hl-border-strong`.
- Verdict slot: eyebrow `NO SCORE`, and beneath it **nothing** — the slot's lower area is
  empty, which is the point. Total slot height still 56/44 so alignment holds.
  (No `—`, no `0`, no `?`, no skeleton.)
- Title at `--hl-text-primary` (full contrast — this is not a disabled item).
- Why-Now eyebrow becomes `MISSING`, body is the one-line summary of what is absent.
- Meta: `CONFIDENCE NOT AVAILABLE · 1 OF 4 CLASSES`.
- CTA: `See what's missing`, neutral.
- In the collapsed Today group, these render as 44px summary rows with just the open
  bracket at `H = 28`, the title, and a chevron.

---

## 9. Why This?

### 9.1 Structure — claims first, sources second

The page must read as *an argument with receipts*, not a bibliography. Order:

```
Top bar          Why this?                        [close ×]
Context line     4 SOURCES · 3 CLASSES · VERIFIED 2026-08-29
─────────────────────────────────────────────────────────
CLAIM ROWS       the substance — plain language
─────────────────────────────────────────────────────────
ALL SOURCES      collapsed group ledger, expands in place
```

**Claim row** — this is the core component.

| Element | Spec |
| --- | --- |
| Container | `padding: 16px 16px`, `border-bottom: 1px solid var(--hl-border-subtle)` |
| Claim text | `--t-body` (15/22), `--hl-text-primary`. One sentence. No bullet, no number. |
| Gap | 10px |
| Source tokens | Row of tappable tokens, 24px tall, `--t-label-xs`, `--radius-xs`, `1px solid var(--hl-border-subtle)`, `padding: 0 6px`, 6px gap, 44px hit area via a padded wrapper. Label is the abbreviated class, e.g. `TT · OFFICIAL`, `PERSONAL`, `RESEARCH`. Tapping opens Citation Detail (§10). |
| Unsupported claim | If the server marks a claim as inference rather than sourced, its token reads `HOOKLAB INFERENCE` and takes a **1px dashed** border. Never hide the distinction. |

Because claims carry the meaning and sources are compact chips beneath them, the page reads
as prose with annotations, not as a reference list. The full grouped ledger is one tap away
at the bottom, for the user who wants it.

### 9.2 Source class order — locked

Groups always render in this order, and absent groups are omitted (except
`MISSING EVIDENCE`, which renders whenever non-empty and is always last):

```
01  PERSONAL
02  TIKTOK · OFFICIAL
03  TIKTOK · ACCOUNT DATA
04  EXTERNAL RESEARCH
05  COMMUNITY SIGNAL
06  HOOKLAB INFERENCE
07  EXPERIMENT
08  MISSING EVIDENCE
```

### 9.3 Class marker system

Every class is identified by **its mono name, always rendered** — colour and marker are
secondary. The marker is a `2px × 14px` vertical rule at the left of the group header.

| Class | Marker | Colour |
| --- | --- | --- |
| PERSONAL | solid rule | `--hl-text-secondary` |
| TIKTOK · OFFICIAL | solid rule | `--hl-signal` |
| TIKTOK · ACCOUNT DATA | solid rule | `--hl-signal` at 60% |
| EXTERNAL RESEARCH | solid rule | `--hl-text-secondary` |
| COMMUNITY SIGNAL | solid rule | `--hl-text-muted` |
| HOOKLAB INFERENCE | **dashed** rule (2px, 3/3) | `--hl-text-muted` |
| EXPERIMENT | **dashed** rule | `--hl-ember` |
| MISSING EVIDENCE | **dotted** rule (2px, 2/3) | `--hl-border-strong` |

Only three hues total across eight classes — Signal Blue for TikTok-verified, Ember for
experiment, neutral for everything else. Eight colours would be the research-paper failure
mode. Differentiation comes from the name and the rule style.

**Group header row** — 32px, marker + `--t-label` class name + `--t-metric` count right-aligned.
**Source row** — 64px, `border-bottom: 1px solid var(--hl-border-subtle)`, name
`--t-body-s` 2-line clamp, meta line `--t-label-xs` muted (`PUBLISHER · 2026-04-12`),
12px chevron right, entire row 64px tap target.

### 9.4 `MISSING EVIDENCE` group

Rows here have no source to open. Each row: `--t-label` class name of the *missing* class +
`--t-body-s` plain-language line describing what is absent. Leading glyph is a 12px **open
bracket** fragment (§7.4), `--hl-border-strong`. No chevron — nothing to open.

### 9.5 Presentation

- **Mobile:** full-screen pushed route with a top bar and a close `×` (44 × 44) at right.
  Back gesture returns to the detail.
- **Desktop ≥1024:** replaces the content of the detail pane, with a back control at the
  pane's top-left. Not a modal, never a centred dialog.
- Scroll position of the underlying detail is preserved on return.

---

## 10. Citation / source detail

### 10.1 Presentation

Bottom sheet on mobile: `--radius-lg` top corners only, `--hl-surface-2`,
`min-height: 60vh`, `max-height: 88vh`, 32 × 4px drag handle centred with 12px above and
below, backdrop `rgba(11,11,9,0.6)`, enter `--dur-sheet` `--ease-out` translateY.
On desktop it takes the detail pane, no sheet, no backdrop.

### 10.2 Content order

```
Source name                          --t-title-m, 3-line clamp
Publisher · SOURCE TYPE              --t-body-s + --t-label chip
─────────────────────────────────────────────────
SNAPSHOT — FROZEN                    the metadata well, §10.3
─────────────────────────────────────────────────
SUPPORTED CLAIM                      quoted block, §10.4
─────────────────────────────────────────────────
[ Open source ↗ ]                    48px, full width
[ Copy link ]                        44px, ghost
```

### 10.3 The frozen snapshot well — the key idea

Historical source metadata must **look historical**. It is rendered as a recessed archival
block, not a live status panel.

```css
.hl-snapshot {
  background: var(--hl-surface-sunken);
  border: 1px solid var(--hl-border-subtle);
  border-top: 2px solid var(--hl-border-strong);   /* the "sealed" edge */
  border-radius: var(--radius-sm);
  padding: 12px 14px;
}
```

Header row: `--t-label-xs`, `--hl-text-muted`, text `SNAPSHOT — FROZEN`.
Then definition rows, 24px each, label in a fixed **96px** column:

| Label | Value format |
| --- | --- |
| `PUBLISHED` | `2026-04-12` |
| `RETRIEVED` | `2026-04-14` |
| `VERIFIED AT` | `2026-04-14 09:31 UTC` |
| `AGE` | `138 DAYS` |
| `STATUS` | `VERIFIED` / `SUPERSEDED` / `UNREACHABLE` — server enumeration only |

All values `--t-metric`, `tabular-nums`, `--hl-text-secondary`.

**Prohibited in this block — non-negotiable:**
- No refresh icon, no "Update", no "Re-check", no pull-to-refresh on the sheet.
- No relative time ("2 days ago", "just now") anywhere — relative time implies liveness.
  **Absolute dates only.**
- No green dot, no "Live", no pulsing indicator, no "synced" language.
- No auto-updating value. The block is inert by design.

`AGE` is stated as a neutral fact in `--hl-text-secondary`, not a warning. Colour changes
only if the **server** marks the source stale/superseded, in which case `STATUS` renders in
`--hl-ember` — still not red, because a superseded source is not an error.

Sheet footer microcopy, `--t-body-s`, `--hl-text-muted`, **[COPY — needs approval]**:
"This is the snapshot HookLab used when it scored this opportunity."

### 10.4 Supported claim block

`padding-left: 12px`, `border-left: 2px solid var(--hl-signal)`, claim in `--t-body`,
`--hl-text-primary`. A 2px left rule — **not a bracket** (no returns). Preceded by
`SUPPORTED CLAIM` in `--t-label-xs` muted.

### 10.5 Actions

- **Open source ↗** — 48px, full width, `1px solid var(--hl-signal)`, transparent fill,
  `--hl-signal` text, `--radius-sm`, trailing 12px external-link glyph.
  `rel="noopener noreferrer"`, `target="_blank"`, and an `aria-label` ending
  "opens in a new tab".
- **Copy link** — 44px ghost. On success the label swaps to `COPIED` in `--t-label` for
  1400ms, then reverts. No toast.
- When `STATUS` is `UNREACHABLE`, `Open source` remains enabled (the URL is still the
  record) but gains a `--t-label-xs` muted line beneath: **[COPY — needs approval]**
  "This URL was unreachable when last checked."

---

## 11. Opportunity Detail and shared interaction states

### 11.1 Detail layout — `SCORE_ELIGIBLE`

```
Top bar      ‹ back      Opportunity            [SCORE 82 on scroll]
─────────────────────────────────────────────────────────
Verdict header    ┌── SCORE            CONFIDENCE
                  │   82               ▪▪▪ HIGH
                  └──
─────────────────────────────────────────────────────────
Title             Why your first 3 seconds are losing
                  half your viewers
                  EDUCATIONAL · TALKING HEAD · ~25 MIN
─────────────────────────────────────────────────────────
WHY NOW           3–4 sentences of plain prose
─────────────────────────────────────────────────────────
Why this?  ›      56px row · 4 SOURCES · 3 CLASSES
─────────────────────────────────────────────────────────
SCORE DIMENSIONS  SERVER-GATED — only if the server exposes
                  per-dimension contributions
─────────────────────────────────────────────────────────
(sticky)          [ Build This Post ]
```

| Block | Spec |
| --- | --- |
| Verdict header | `padding: 20px 16px`, flex row. Bracket `H = 72`, `W = 2px`, `R = 14`. Numeral `--t-score-xl` (44). Confidence sits **right-aligned on the same row**, separated by `margin-left: auto` and a 1px `--hl-border-subtle` vertical rule with 16px of padding either side. The rule is the visual assertion that these are two different quantities. |
| Title | `--t-title-l` (24/29), 16px gutters, `text-wrap: balance` |
| Meta line | `--t-label`, muted, ` · ` separated. Production estimate appears here **only if server-provided**. |
| Why Now | `--t-body` (15/22), `--hl-text-secondary`, eyebrow `WHY NOW` in `--t-label-xs`. Full text, no clamp. Measure caps at 62ch on desktop. |
| Why this? row | 56px, full-bleed hairline top and bottom, label `Why this?` in `--t-title-s`, right side `4 SOURCES · 3 CLASSES` in `--t-label` muted + 12px chevron. Whole row is the tap target. |

**Score dimensions — SERVER-GATED** (founder rule, §17 Q3). Numeric or component
contributions render **only if the authoritative server read model exposes them**.
Row: 40px, `--t-label` dimension name left (fixed 132px column), a `flex: 1` track
(2px, `--hl-border-strong`) with a `--hl-signal` fill, and `--t-metric` value right.
If the server sends dimension names but no contribution values, render the names plus the
server-owned state words only — **never a bar fill, a percentage, or a contribution amount
the client derived.** If it sends no dimensions at all, the block does not render.

### 11.2 Sticky action bar

`background: var(--hl-surface-2)`, `border-top: 1px solid var(--hl-border-subtle)`,
`padding: 12px 16px calc(12px + env(safe-area-inset-bottom))`.

| State | Primary | Secondary |
| --- | --- | --- |
| `SCORE_ELIGIBLE` | `Build This Post` — 48px, fill `--hl-signal`, text `--hl-bg`, `--radius-sm`, `--t-title-s` | — |
| `EXPERIMENT_ONLY` | `Set up experiment` — 48px, transparent fill, **1.5px dashed** `--hl-ember-stroke`, text `--hl-ember` | — |
| `INSUFFICIENT_EVIDENCE` | `See what's missing` — 48px, transparent, 1px `--hl-border-strong`, text `--hl-text-primary` | `Run this as an experiment` (44px ghost, Ember text) **only when the server marks a next learning opportunity** |

The insufficient-evidence detail **never shows a disabled Build button.** A disabled
primary reads as a broken feature; the state is not broken, it is informative. There is
always a real next action.

### 11.3 `EXPERIMENT_ONLY` detail

Verdict header: dashed bracket, Ember; eyebrow `EXPERIMENT`; value `TEST` in
`--t-score-xl`, `--hl-ember`. Right side: `CONFIDENCE  NOT AVAILABLE`, empty dashed
segments.

Framing line directly beneath the title, `--t-body-s`, `--hl-text-secondary`
**[COPY — needs approval]**:
"No score yet — this is a test designed to produce the evidence."

Then the **experiment definition block** — a definition grid, label column fixed at
`104px`, `--t-label` muted, values `--t-body`; rows separated by 1px hairlines, 14px
vertical padding.

| Row | Value treatment |
| --- | --- |
| `HYPOTHESIS` | Full-width sans paragraph, `--t-body`, `--hl-text-primary`. Breaks out of the two-column grid — it is prose, not a field. |
| `VARIABLE` | `--t-label`, `--hl-text-primary` (server enumeration) |
| `METRIC` | `--t-label`, `--hl-text-primary` |
| `WINDOW` | `--t-metric`, e.g. `14 DAYS` |
| `SAMPLE TARGET` | `--t-metric`. When unknown: the literal word `UNKNOWN` in `--hl-text-muted` with a `1px dashed var(--hl-border-strong)` bottom border, plus a `--t-body-s` muted line **[COPY — needs approval]** "Not known until the experiment starts." **Never `—`, never `0`, never omitted, never estimated.** |

**Control / Variant** render as two side-by-side blocks beneath the grid — this is the
clearest expression of the whole encoding:

```
┌─────────────────┐  ┌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┐
│ CONTROL         │  ╎ VARIANT       ╎
│ solid 1px       │  ╎ dashed 1.5px  ╎
│ --hl-border-    │  ╎ --hl-ember-   ╎
│   strong        │  ╎   stroke      ╎
│ text primary    │  ╎ text primary  ╎
└─────────────────┘  └╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┘
```
`display: grid; grid-template-columns: 1fr 1fr; gap: 12px;` — stacks to one column below
340px of available width. Each block: `--radius-md`, `padding: 12px`, label in
`--t-label-xs`, body in `--t-body-s`.

Tone check for QA: **nothing on this screen may read as a warning.** No triangle glyph, no
"caution", no reduced opacity, no `--hl-fail` anywhere, no "unverified" language. Ember is
the colour of *deliberate testing*, and this screen is the reference for that meaning.

### 11.4 `INSUFFICIENT_EVIDENCE` detail

Verdict header: **open bracket**, neutral. Eyebrow `NO SCORE`, and the numeral position is
**empty**. Right side: `CONFIDENCE  NOT AVAILABLE`.

Headline replaces the Why-Now block, `--t-title-s`, `--hl-text-primary`
**[COPY — needs approval]**:
"We don't have enough evidence to score this yet."
Followed by one `--t-body` line of what would change that.

Then three blocks in order:

**`MISSING EVIDENCE`** — rows of `--t-label` class name + `--t-body-s` description, each
led by a 12px open-bracket fragment in `--hl-border-strong`. 1px hairline separated.

**`BLOCKED DIMENSIONS`** — row per dimension: name in `--t-label` (132px column),
then a 2px track in `--hl-border-strong` whose fill region is rendered as a
`1px dashed` outline with **no fill** (the shape of an unknown), then `BLOCKED` in
`--t-label`, `--hl-text-muted`, right-aligned. **No number, no partial bar.**
Beneath each, `--t-body-s` muted: which missing input blocks it.

**`NEXT LEARNING OPPORTUNITY`** — renders **only when the server provides one.**
`border-left: 2px dashed var(--hl-ember-stroke)`, `padding-left: 12px`,
eyebrow in `--hl-ember`, then a `--t-body` description of the experiment that would
unblock this. This is the one place Ember appears on this screen, and it is doing its
normal job: marking a hypothesis.

Chrome for this whole screen is **neutral** — `--hl-border-strong`, `--hl-text-secondary`.
No `--hl-fail`, no error block, no alert icon. Full text contrast throughout.

### 11.5 Interaction states — buttons

| | Primary (Signal) | Outline | Ghost | Experiment (Ember dashed) |
| --- | --- | --- | --- | --- |
| Height | 48 (44 for secondary) | 48 / 44 | 44 | 48 |
| Padding | `0 20px` | `0 20px` | `0 12px` | `0 20px` |
| Radius | `--radius-sm` | `--radius-sm` | `--radius-sm` | `--radius-sm` |
| Type | `--t-title-s` | `--t-title-s` | `--t-body-s` | `--t-title-s` |
| Rest | fill `--hl-signal`, text `--hl-bg` | 1px `--hl-signal`, text `--hl-signal` | text `--hl-text-secondary` | 1.5px dashed `--hl-ember-stroke`, text `--hl-ember` |
| Hover | fill `--hl-signal-bright` | bg `--hl-signal-dim` | text `--hl-text-primary` | bg `--hl-ember-dim` |
| Pressed | fill `--hl-signal-press`, `transform: translateY(1px)` | bg `--hl-signal-dim`, border `--hl-signal-press` | bg `--hl-border-subtle` | bg `--hl-ember-dim`, border `--hl-ember-press` |
| Focus-visible | `outline: 2px solid var(--hl-focus); outline-offset: 2px` | same | same | same |
| Disabled | fill `--hl-border-subtle`, text `--hl-text-muted`, `cursor: not-allowed`, `aria-disabled="true"` (kept focusable) | border `--hl-border-subtle`, text `--hl-text-muted` | text `--hl-text-muted` | border 1px solid `--hl-border-subtle`, text muted, **dash removed** so disabled never reads as "hypothesis" |
| Loading | label replaced by the scan bar (§13.2) at label width; width **locked** to the rest width so nothing reflows; `aria-busy="true"` | same | same | same |

Hover states apply only under `@media (hover: hover)`. Touch gets the pressed state only.
Transitions: `background-color, border-color, color 140ms var(--ease-out)`. Never animate
`width`, `height`, or `transform: scale` on a button.

### 11.6 Interaction states — rows, cards, chips

| Element | Hover | Pressed | Focus-visible | Selected |
| --- | --- | --- | --- | --- |
| Opportunity card (`row`) | `background: var(--hl-surface-1)` | `background: var(--hl-surface-2)` | 2px `--hl-focus` outline, offset −2px (inset, so it doesn't clip on the gutter) | desktop only: `--hl-surface-1` + 2px `--hl-signal` left rule |
| Opportunity card (`lead`) | `border-color: var(--hl-border-strong)` | `background: var(--hl-surface-2)` | outline offset 2px | — |
| List row (source, settings) | `background: var(--hl-surface-1)` | `background: var(--hl-surface-2)` | inset outline | — |
| Chip | `border-color: var(--hl-border-strong)` | `background: var(--hl-surface-2)` | outline offset 2px | `--hl-signal-dim` fill + 1px `--hl-signal` + 500 weight + leading 8px filled square |
| Source token | `border-color: var(--hl-signal)` | `background: var(--hl-signal-dim)` | outline offset 2px | — |

**Disabled rows do not exist in this product.** If a row cannot be opened, it is not a row —
it is static content (see the `MISSING EVIDENCE` rows, which have no chevron and no hover).

---

## 12. Build This Post

### 12.1 Shell

Build is a **focused task flow**: the bottom tab bar is hidden, the top bar's back control
is the exit, and the three steps are always visible and always navigable.

```
Top bar     ‹      Build            V2 ⌄
Step header 01 HOOKS   02 SCRIPT   03 SHOT LIST
─────────────────────────────────────────────────
content, scrolls
─────────────────────────────────────────────────
(sticky)   Regenerate            Next: Script ›
```

**Step header** — 44px tall, `border-bottom: 1px solid var(--hl-border-subtle)`,
`display: flex`, each step `flex: 1`, centred, min 44px tall tap target.

| Step state | Treatment |
| --- | --- |
| Active | `--t-label`, `--hl-text-primary`, plus a **2px `--hl-signal` bottom rule** spanning the step's width, sitting on the header's border |
| Complete | `--t-label`, `--hl-text-primary`, no rule, plus a leading 6px filled square |
| Pending | `--t-label`, `--hl-text-muted`, leading 6px hollow square, not tappable, `aria-disabled="true"` |

The numeric prefixes (`01`, `02`, `03`) are legitimate here because the build genuinely is
an ordered sequence with dependencies — the script depends on the chosen hook, the shot
list on the script. They are not decoration.

**Sticky footer** — `Regenerate` (ghost, left) + primary (right):
`Next: Script ›` → `Next: Shot list ›` → `Copy all`. Buttons sized to content, 44px, with
`gap: 12px` and `justify-content: space-between`.

**Not a giant editor — and not an editor at all in P0.** Hooks, Script and Shot List are
**read-only** (founder decision, §17 Q4). Content renders as read/record-ready blocks, each
carrying a 32 × 32 copy icon button (44px hit area) at its top-right where copying the block
is useful. Block text is not focusable, carries no caret, no `contenteditable`, and no
affordance suggesting it can be changed. Inline editing is deferred to v1.1 and needs its
own product and design spec. The user's levers in P0 are **selecting** a hook, **copying**,
and **regenerating** a step.

### 12.2 Hooks

Three variant blocks, `--hl-surface-1`, `1px solid var(--hl-border-subtle)`,
`--radius-md`, `padding: 14px`, `gap: 12px` between blocks.

```
VARIANT A                              QUESTION      ← 20px header row
──────────────────────────────────────────────────   ← 1px hairline, 12px below
"What if your first line is
 costing you the view?"                              ← --t-hook (18/25)
DELIVERY                                             ← --t-label-xs muted, 10px above
Direct, quick pause after line one                   ← --t-body-s secondary
                              [copy]  [ Use ]        ← 44px action row
```

| Element | Spec |
| --- | --- |
| Variant label | `--t-label`, `--hl-text-primary`, text `VARIANT A/B/C` |
| Type label | `--t-label`, `--hl-text-muted`, right-aligned. Server enumeration (`QUESTION`, `STATEMENT`, …) — **render exactly what the server sends; do not map or rename.** |
| Hook text | `--t-hook`, `--hl-text-primary`, wrapped in typographic quotes. Large enough to read at arm's length while filming. |
| Delivery | eyebrow `DELIVERY` + `--t-body-s`, `--hl-text-secondary` |
| `Use` | 44px outline button, Signal Blue. Sets the hook for the script step. |
| Selected | `border-left: 2px solid var(--hl-signal)` on the block + a `SELECTED` chip in the header row (`--t-label-xs`, `--hl-signal-dim` fill). `Use` becomes `Selected` and is `aria-pressed="true"`. |

**Ranking prohibition — explicit.** No "Best", "Recommended", "Top pick", star, crown,
first-position emphasis, or ordering implication. `VARIANT A` is a name, not a rank; all
three blocks are visually identical in weight. Only render a distinction if the server
sends an explicit field for it, and then render exactly that field's label.

### 12.3 Script

Optimised for scanning and reading aloud, not for editing.

Each segment is a block with a role eyebrow and a 2px left rule. The rule's style encodes
the segment's nature:

| Segment | Eyebrow | Left rule | Body |
| --- | --- | --- | --- |
| `HOOK` | `--t-label-xs`, `--hl-signal` | 2px solid `--hl-signal` | `--t-script` (16/26), `--hl-text-primary` |
| `BODY` | `--t-label-xs`, muted | 2px solid `--hl-border-strong` | `--t-script`, `--hl-text-primary` |
| `CTA` | `--t-label-xs`, `--hl-signal` | 2px solid `--hl-signal` | `--t-script`, `--hl-text-primary` |
| `ON-SCREEN TEXT` | `--t-label-xs`, muted | 2px **dashed** `--hl-border-strong` | **Mono** `--t-metric` at 14/22, `--hl-text-secondary` — it is literal overlay copy, so it is set in the machine face |

Blocks: `padding-left: 12px`, 20px gap between segments. 16/26 line-height on the body is
deliberately generous — this text gets read off a phone while filming.

**SERVER-GATED:** per-segment duration (`0:07`) renders right-aligned in the eyebrow row in
`--t-metric`, **only if the server provides it.** Do not compute a read-time client-side.
When absent, the eyebrow row carries the role label alone.

**"Supported by 2 sources" — the subtle interaction**

When the server marks a sentence as backed by citations:

- The sentence gets `text-decoration: underline; text-decoration-style: dotted;
  text-underline-offset: 4px; text-decoration-color: var(--hl-signal);` at ~60% alpha.
- A trailing mono token `2 SRC` in `--t-label-xs`, `--hl-signal`, 4px before it.
- **No highlight fill, no icon, no superscript number, no colour change to the sentence
  text.** The dotted underline is the shape cue; the token carries the count. Both survive
  greyscale.
- Tap / click → a bottom sheet (mobile) or popover (desktop, 320px, anchored below the
  sentence) titled `SUPPORTED BY 2 SOURCES`, listing the sources as the standard 64px
  source rows from §9.3. Each opens Citation Detail.
- Markup: `<button class="hl-supported" aria-expanded="false" aria-label="Supported by 2
  sources. Activate to view sources.">`. It must be a real button — this is the only
  in-prose interactive element in the product and it has to be keyboard-reachable.
- Focus-visible: 2px `--hl-focus` outline with `outline-offset: 2px` and
  `border-radius: 2px` on the inline box.

### 12.4 Shot List

Operational. Each shot is a step someone executes with a phone in one hand.

```
│ 01   SCREEN RECORDING                    0:00–0:06
│      Open analytics dashboard
│      ──────────────────────────────────
│      VOICEOVER   "Most people never look at this number."
│      ON-SCREEN   "retention @ 3s"
│
│ 02   TALKING HEAD                        0:06–0:14
```

| Element | Spec |
| --- | --- |
| Index column | fixed `32px`, numeral `--t-metric` at 20/20, `--hl-text-primary`, top-aligned, zero-padded (`01`) |
| The spine | a `1px` vertical rule in `--hl-border-subtle` at `x = 15.5px`, running from the bottom of one index numeral to the top of the next. It is what makes the list read as a sequence rather than a stack. Does **not** extend above the first or below the last numeral. |
| Shot type | `--t-label`, `--hl-text-primary`. Server enumeration. |
| Timing | `--t-metric`, `--hl-text-muted`, right-aligned. **SERVER-GATED** — only if server-provided; omitted entirely when absent. |
| Action line | `--t-body` (15/22), `--hl-text-primary` — the instruction |
| Sub-rows | `--t-label-xs` label in a fixed `76px` column + `--t-body-s` value. `VOICEOVER` values in sans and quoted; `ON-SCREEN` values in mono (literal overlay copy), matching §12.3. |
| Separator | 1px `--hl-border-subtle` between shots, 16px above and below |
| Padding | `16px 16px 16px 0`, left inset comes from the 32px index column |

**Shot check-off — omitted in P0 unless the server persists it** (founder decision,
§17 Q6). If and only if check-off state is persisted server-side, each shot gains a trailing
44 × 44 checkbox (20px square, `--radius-xs`); checked dims the index numeral to muted and
strikes through the action line. **A client-only checkbox is prohibited** — one that forgets
on reload is worse than none, because a creator mid-shoot would trust it. Absent
persistence, the shot list renders without any checkbox column and the layout closes up.

### 12.5 Build versions and regeneration

**Version control** — in the top bar's right slot: `V2 ⌄` in `--t-metric`, 44px hit area.
Opens a version sheet:

```
VERSIONS
─────────────────────────────────
V2   CURRENT   14:32   HOOKS REGENERATED     ✓
V1             14:07   INITIAL BUILD
─────────────────────────────────
```
Rows 56px; version label `--t-metric`; `CURRENT` chip in `--t-label-xs`,
`--hl-signal-dim`; timestamp `--t-metric` muted (absolute, never relative); change scope in
`--t-label` muted — **rendered only if the server supplies it**, otherwise the column is
omitted. Selecting an older version shows `Restore V1` as the sheet's primary action.

**Regenerating** a single step:
1. Only that step's content is replaced. The other steps keep their content and their
   completion state.
2. The step's blocks cross-fade at `--dur` (opacity only, no height animation, container
   height locked to the taller of the two during the transition to prevent layout jump).
3. Changed blocks carry a `REGENERATED` chip — `--t-label-xs`, 20px, `--radius-xs`,
   `1px solid var(--hl-border-subtle)`, muted — for the remainder of the session.
4. `Regenerate` is disabled with `aria-busy="true"` while in flight, and the step header's
   active step shows the scan (§13.2) on its 2px rule.

**Rules:** regeneration never silently discards — the previous version is always reachable
from the version sheet. Regenerating hooks does **not** auto-regenerate the script; if the
selected hook no longer exists in the new set, the script step returns to pending and the
step header shows it as pending rather than complete. **A visual diff between versions is
deferred beyond P0** (founder decision, §17 Q7) — do not build a diff interface. The version
list plus restore is the whole surface, and existing immutable build/version semantics are
preserved unchanged.

---

## 13. Loading, generation and failure

### 13.1 Principles

- **No fake percentages.** No `0–100%`, no ETA, no determinate progress bar of any kind.
- **No generic AI motion.** No sparkles, no shimmer sweep, no pulsing orb, no gradient
  wash, no typing-dots.
- Show **which phase**, because that is a fact the system actually knows.
- Motion vocabulary is limited to two ideas, both derived from the product: *the scan*
  (analysis) and *bracket assembly* (a judgement being formed).

### 13.2 The scan — the primary loading motion

A `24px` segment of `--hl-signal` travelling along a 1px hairline, left to right.

```css
@keyframes hl-scan {
  0%   { transform: translateX(-24px); }
  70%  { transform: translateX(100%); }
  100% { transform: translateX(100%); }   /* 30% hold — reads as "reading, then thinking" */
}
.hl-scan-track { position: relative; height: 1px; background: var(--hl-border-subtle);
                 overflow: hidden; }
.hl-scan-track::after { content: ""; position: absolute; inset: 0 auto 0 0;
                        width: 24px; background: var(--hl-signal);
                        animation: hl-scan var(--dur-scan) var(--ease-in-out) infinite; }
```

Used for: the active phase row in the build loader, the active step's 2px rule during
regeneration, and inside a loading button at label width. **Never more than one scan
visible at a time.**

### 13.3 Skeletons

1px-bordered blocks at the real component's dimensions, `background: var(--hl-surface-1)`,
`--radius-md`, animating `opacity` between `1` and `0.55` over 900ms `--ease-in-out`.
**No shimmer gradient, no moving highlight.** Skeletons never render a bracket — a bracket
asserts an epistemic state, and a skeleton knows nothing yet.

### 13.4 Reduced motion

`@media (prefers-reduced-motion: reduce)`:

| Motion | Replacement |
| --- | --- |
| The scan | Static 24px `--hl-signal` segment at the track's left. Position never changes. |
| Bracket assembly | Bracket renders complete, immediately. |
| Skeleton pulse | Static at `opacity: 0.7`. |
| Sheet enter | Opacity-only, 120ms, no translate. |
| Cross-fade on regenerate | Instant swap. |
| Button press translate | Removed. |

**Nothing is communicated by motion alone.** Every loading state's phase is stated in text,
so removing all animation loses zero information. That is the test.

### 13.5 Build loading screen

Full-screen within the build shell, replacing content while the step header stays visible.

**Founder decision (§17 Q5): do not add phase streaming to the backend for the sake of this
screen.** Which of the two treatments below ships is decided entirely by what the existing
build endpoint already exposes.

#### 13.5a Default — the single truthful state

This is the P0 treatment unless real phase events already exist.

```
        ┌──
        │            ← bracket assembly, 900ms, once, then holds solid
        └──

BUILDING THIS POST

BUILDING
━━━━━━━━━━━━━━━━━━━━━━   ← the scan
```

- One row, `--t-label`, `--hl-text-primary`, reading `BUILDING`, with the scan track
  directly beneath it. No phase list, no squares, no step enumeration.
- The screen states exactly one thing, and it is true: work is in progress. That is the
  entire claim. **Never simulate the four-phase sequence on a timer, an interval, or an
  animation keyframe** — a phase list the server is not driving is fabricated status, and it
  would be the one place in this product where the UI asserts something it does not know.

#### 13.5b Only if the server already streams phases

```
BUILDING THIS POST

▪  ANALYZING EVIDENCE
▪  BUILDING HOOKS
━━━━━━━━━━━━━━━━━━━━━━   ← the scan, under the active row
▫  WRITING SCRIPT
▫  PLANNING SHOTS
```

- Phase rows: 32px, `--t-label`. Complete = `--hl-text-primary` + 6px filled square.
  Active = `--hl-text-primary` + the scan track directly beneath. Pending =
  `--hl-text-muted` + 6px hollow square. Non-colour-only: the square's fill and the text
  weight both change.
- Phase labels are **server-owned strings**, rendered as sent. The four shown above are
  sample UI content, not a client-side list to map onto events.
- Every row's state must trace to a received event. A phase never advances on a timeout.

#### Common to both

- **Bracket assembly**: the top return draws (0–300ms), the vertical stroke draws
  (300–700ms), the bottom return draws (700–900ms), via `stroke-dasharray`/`dashoffset` on
  an SVG path. Runs **once**, on entry, then holds. This is the only decorative use of the
  Bracket in the product and it is justified because the screen is literally about a
  judgement being formed. Disabled under reduced motion.
- After 20s with no state change, append a `--t-label-xs` muted line: `STILL WORKING`.
  No percentage, no ETA, no apology.
- `aria-live="polite"` on the status container, `role="status"`. In 13.5a it announces once
  on entry; in 13.5b each phase change announces once (`"Building hooks"`).

### 13.6 Error block — the shared component

```css
.hl-error {
  background: var(--hl-surface-1);
  border: 1px solid color-mix(in srgb, var(--hl-fail) 40%, transparent);
  border-radius: var(--radius-md);
  padding: 16px;
}
```

Structure: a state word in `--t-label`, `--hl-fail`, preceded by a 16px square outline
glyph containing a mono `!` — **the word is always present**, so the state never depends on
colour. Then a `--t-body` explanation in `--hl-text-primary`, then actions.

**Language rules:** factual, calm, one sentence of what happened, one of what to do. No
apology, no exclamation, no "Oops", no "Something went wrong", no blame, no error codes in
the primary line (a `--t-label-xs` muted reference id may sit at the bottom if the server
provides one).

**Ember never appears in an error block. `--hl-fail` never appears outside one.** That
separation is what keeps Ember readable as "experiment" rather than "caution".

### 13.7 The five failure states

**[All copy below is COPY — needs approval.]**

| # | State word | Explanation | Actions | Notes |
| --- | --- | --- | --- | --- |
| 1 | `BUILD FAILED` | "The generation provider didn't return a result." | `Try again` (primary) · `Back to opportunity` (ghost) | AI provider failure. Retry is safe and is the primary. |
| 2 | `UNSUPPORTED VARIABLE` | "HookLab can't run an experiment on this variable yet." + the variable name in `--t-label` on its own line | `Back to opportunity` (primary) only | **No retry** — retrying deterministically fails. Offering it would be dishonest. |
| 3 | `OFFLINE` | "No connection. Nothing you've built has been lost." | `Retry` (primary) | Also renders as a 32px top-bar strip when connection drops mid-flow, rather than a full block. |
| 4 | `STEP FAILED` | "Hooks are ready. The script didn't generate." | `Retry script` (primary) · `Back` (ghost) | **Partial failure: completed steps stay intact and visible.** The error block renders inline in the failed step only; the step header keeps `01 HOOKS` marked complete. Never discard completed work. |
| 5 | `BLOCKED` | "This opportunity doesn't have enough evidence to build from." | `See what's missing` (primary) | **Renders in neutral chrome, not the error block** — `1px solid var(--hl-border-strong)`, state word in `--hl-text-muted`. Blocked is a product state, not a failure. Reuses the `MISSING EVIDENCE` list from §11.4 beneath it. |

State 5 is the one to QA hardest: if it ever renders in red, the state model has been
misread.

---

## 14. Light mode

### 14.1 The principle

Light mode is **re-derived, not inverted.** An inversion of a warm near-black UI produces a
cold grey UI with accents that fail contrast and 1.5px strokes that vanish. The light theme
keeps the same *relationships* — same hierarchy, same warmth, same restraint — with values
re-chosen for a light ground.

### 14.2 What is preserved

| Preserved | How |
| --- | --- |
| Hierarchy | Identical. Same sizes, same weights, same spacing, same component order. Nothing reflows between themes. |
| Warmth | `#FBFAF7` ground and `#6E675C` muted keep the same warm bias as `#0B0B09` and `#8A8377`. No cold greys. |
| Signal Blue | Hue preserved; value darkened for text (`#1E6FA8`) and strokes (`#2E86C4`). The brand colour is the hue, not the hex. |
| Ember | Same: `#A85B18` for text, `#C77A2E` for strokes. Still the only hypothesis colour. |
| Bracket visibility | Stroke tokens are separate from text tokens precisely so the bracket can be darkened independently. |
| Metric contrast | Mono numerals go to `#0B0B09` — the locked near-black becomes the ink. Score numerals are the highest-contrast element on the screen in both themes. |
| Source labels | Class names stay mono, stay uppercase, stay muted; only the muted value changes. The rule-style differentiation (solid / dashed / dotted) is theme-independent. |

### 14.3 What changes beyond colour tokens

1. **Card elevation inverts its mechanism.** In dark, the `lead` card is *lighter* than the
   ground (`#131310` on `#0B0B09`). In light, it is *white on off-white* (`#FFFFFF` on
   `#FBFAF7`) — a smaller step — so it also takes a slightly stronger border
   (`--hl-border-subtle` `#E5E1D8`) plus a single soft shadow:
   `box-shadow: 0 1px 2px rgba(11,11,9,0.04)`. **This is the only shadow in the product.**
   Dark mode has none.
2. **The frozen snapshot well** reads recessed in dark via a darker fill. In light, a darker
   fill would read as *emphasis*, so it uses `--hl-surface-sunken` `#F1EEE6` (a warm step
   down) plus the same 2px `--hl-border-strong` top edge. QA target: it must read as
   *archival*, not *highlighted*.
3. **The open bracket** is the highest-risk element (§7.8). Verify on a real device.
4. **Signal Blue as a fill** (the primary button) uses `--hl-signal` `#1E6FA8` with
   `#FFFFFF` text in light mode — **not** `#6BB8F2` with near-black text, which is
   unreadable at button-label size on a light ground.
5. **`--hl-signal-dim` and `--hl-ember-dim`** drop from 12% to 9% alpha, because tinted
   fills read stronger on a light ground.

### 14.4 Theme switching

Three states, per platform convention: `SYSTEM` (default) · `DARK` · `LIGHT`.
Implement as `data-theme` on the root with `prefers-color-scheme` as the unset default.
No transition animation on theme change — an animated theme swap is a novelty, and it makes
the change feel unreliable. Instant swap.

---

## 15. Accessibility

| Requirement | Implementation |
| --- | --- |
| **Tap targets ≥ 44px** | Every interactive element. Where the *visual* element is smaller (24px source token, 32px copy icon, 20px checkbox, 32px filter chip), the **tap wrapper** is padded to 44px minimum. Verified list: source tokens, copy buttons, shot checkboxes, filter chips, version selector, close ×, back chevron, `Use` buttons, in-prose `Supported by` buttons. |
| **Contrast** | Body text ≥ 4.5:1; `--hl-text-muted` is set at the 4.5:1 floor in both themes and is never used below 11px. Graphic strokes (bracket, rules, tracks) ≥ 3:1 — with the deliberate exception of the open bracket (§7.8), which is flagged for device QA. Score numerals ≥ 12:1 in both themes. |
| **Keyboard** | Full tab order on every screen. `:focus-visible` = `outline: 2px solid var(--hl-focus); outline-offset: 2px` — never `outline: none`. Inset offset (`-2px`) on full-bleed rows so the ring is not clipped. Bottom sheets trap focus, restore focus to the trigger on close, and close on `Escape`. The build step header is arrow-key navigable as a tablist. |
| **Screen reader labels** | Score: `aria-label="Score 82 out of 100"`. Confidence: `aria-label="Confidence: growing, 2 of 3"`. Bracket SVGs: `aria-hidden="true" focusable="false"` — they are decorative *relative to the label that always accompanies them*. State: the mono state word is real text, never a background image or a CSS pseudo-element. Source tokens: `aria-label="Source: TikTok official. Open source detail."` |
| **Reduced motion** | §13.4. Nothing is communicated by motion alone. |
| **Non-colour-only status** | Enforced everywhere: bracket **geometry** (solid / dashed / open) carries state; confidence carries a **word** beside the segments; source classes carry a **name** and a **rule style**; nav active carries **corner ticks** and a weight change; phase rows carry **filled vs hollow squares**; error blocks carry a **state word**; selected chips carry a **filled square** and a weight change. |
| **Readable metric labelling** | Every numeral has a mono label above or beside it — no bare numbers. Units are explicit (`~25 MIN`, `138 DAYS`, `14 DAYS`). Scores never carry `%`. All numeric columns use `tabular-nums`. |
| **Text scaling** | Layout must survive 200% text zoom and iOS Dynamic Type at the largest non-accessibility size. The verdict slot's fixed 76px width is the main risk: at large text the score numeral must be allowed to shrink to `--t-score-m` rather than overflow. Specify `container-query`-based step-down, not clipping. |
| **Motion-safe autoplay** | No autoplaying media anywhere in P0. |
| **Language** | `lang` set on the root. Uppercase applied via CSS only, so screen readers do not spell out labels. |

---

## 16. Responsive behaviour summary

| Component | Mobile (390) | Tablet (768) | Desktop (1024+) |
| --- | --- | --- | --- |
| Shell | Top bar 52 + bottom tabs 56 | Same | Left rail 232, no tabs |
| Content width | 390 − 32 gutter | 640 centred | 720 (760 at 1440) |
| Today list | Lead card + hairline rows | Same | Same; rows 96px; selection opens right pane |
| Detail | Pushed route | Pushed route | Right pane 480 (560 at 1440) |
| Why This? | Full-screen route | Full-screen route | Replaces pane content |
| Citation detail | Bottom sheet | Bottom sheet | Replaces pane content, no backdrop |
| Build | Full-screen flow, tabs hidden | Same | In pane, or full-width if no pane open |
| Bracket | `W 1.5 / R 10 / G 12` | Same | `W 1.5 / R 12 / G 16` |
| Score numeral | 40 (lead) / 28 (row) | Same | Same |
| Script measure | full width − 32 | 62ch | 62ch |
| Control/Variant | 2-up, stacks < 340px available | 2-up | 2-up |
| Sticky action bar | Fixed to viewport | Fixed to viewport | Pinned to pane |

**Desktop is not a stretched phone.** The two-pane master/detail is the substantive desktop
idea: the list stays visible while a detail is read, which is how someone actually triages
opportunities on a laptop. Nothing is centred in a 1440px void.

---

## 17. Founder decisions — RESOLVED and LOCKED

All ten questions raised in the original handoff were answered by the founder on
**2026-09-01**. They are settled. Implement to them; do not reopen them mid-build, and do
not reinterpret them if a later screen makes one inconvenient.

Three of the ten (Q3, Q6, Q8) resolved to **server-gated rules** rather than fixed layouts —
what renders depends on what the authoritative read model already exposes. In every one of
those three, the fallback is to render *less*, never to synthesise a value.

| # | Decision | What it means in the UI | Spec |
| --- | --- | --- | --- |
| **Q1** | **Card → Detail → Build.** The Detail is not skippable in P0. | Card CTA opens the Opportunity Detail. `Build This Post` lives only on the Detail's sticky action bar. No shortcut from the list. | §8.3, §11.2 |
| **Q2** | **`TEST` in the verdict slot, Ember mono.** No glyph substitute, nothing score-like. | `EXPERIMENT_ONLY` renders eyebrow `EXPERIMENT` and the word `TEST` where a numeral would sit. Never a number, dash, blank or symbol. | §8.5 C, §11.3 |
| **Q3** | **Dimension contributions are server-gated.** | Numeric or component contributions render only if the authoritative read model exposes them. Otherwise: dimension names plus server-owned state words, no track fill. Never an invented bar fill, percentage or contribution amount. | §11.1, §11.4 |
| **Q4** | **Editing is not P0.** | Hooks, Script and Shot List are read-only with Copy affordances. No caret, no `contenteditable`, no edit affordance. Inline editing is v1.1 and needs its own spec. | §12.1 |
| **Q5** | **No streaming added for design's sake.** | If the build endpoint does not already emit real phase events, ship one truthful `BUILDING` state with the scan. Never simulate phases on a timer. | §13.5a / §13.5b |
| **Q6** | **Shot check-off only if persisted.** | If the server does not persist check-off state, omit checkboxes entirely in P0 and close up the layout. No client-only checkbox. | §12.4 |
| **Q7** | **Version diff deferred beyond P0.** | Version list plus restore is the entire surface. Existing immutable build/version semantics preserved unchanged. Do not build a diff interface. | §12.5 |
| **Q8** | **Evidence review read-only.** | Unless the backend already exposes persisted inclusion/exclusion, the screen only reads. No client-only source toggles. | §6.3 |
| **Q9** | **`EARLY` / `GROWING` / `HIGH` are the only confidence values.** Absent confidence is genuinely absent. | Never coerce missing or unknown confidence into `EARLY`. Render `NOT AVAILABLE`, or the server-owned presentation value for absence. | §8.4 |
| **Q10** | **Production estimate is optional.** | When `estimatedProductionMinutes` is absent, omit the row/item and its separator entirely. No dash, no zero, no inferred estimate. | §8.3, §11.1 |

### 17.1 The through-line

Seven of the ten decisions say the same thing in different places: **when the server does not
supply something, the UI shows less rather than inventing more.** An omitted row, an absent
numeral, a single honest status line and a read-only screen are all acceptable outcomes. A
dash standing in for a number, a bar with a guessed fill, a timer pretending to be progress,
a checkbox that forgets, and `EARLY` standing in for unknown are not.

That is the same principle the Bracket encodes geometrically — solid where evidence closes
the frame, open where it does not. If an implementation question arises that this section
does not cover, resolve it that way.

### 17.2 Remaining unknowns — resolvable by reading the backend, not by asking

These are not open design questions. Codex should determine each by inspecting the
authoritative read model and then follow the rule already written above.

| Unknown | Rule if present | Rule if absent |
| --- | --- | --- |
| Per-dimension contributions | Render tracks with real values (§11.1) | Names + state words only |
| Build phase events | §13.5b phase list, labels rendered as sent | §13.5a single `BUILDING` row |
| Shot check-off persistence | Checkbox column (§12.4) | No checkbox column |
| Per-source inclusion persistence | Row toggles (§6.3) | Read-only rows |
| `estimatedProductionMinutes` | `~25 MIN` item in the meta row | Item and separator omitted |
| Per-segment script durations | `0:07` in the eyebrow row | Role label alone |
| Shot timings | `0:00–0:06` right-aligned | Omitted |
| Server-owned absence label for confidence | Render the server's value | `NOT AVAILABLE` |

## 18. Codex implementation checklist

Build in this order. Each group is shippable and testable on its own.

**Groups 1–3 are cleared to start now** — tokens, the Bracket and the Opportunity Card
depend on no unresolved decision. Groups 4–9 carry the founder decisions of §17; the
server-gated items in §17.2 are settled by reading the read model, not by asking.

**Group 1 — foundations**
- [ ] Token layer: colour (dark + light), type, space, radius, motion, per §3. One CSS custom-property set; components never reference a literal.
- [ ] `-stroke` token aliasing so bracket CSS is theme-agnostic (§3.2).
- [ ] Instrument Sans + JetBrains Mono self-hosted woff2 with real fallback stacks.
- [ ] `data-theme` root switching with `prefers-color-scheme` default, no transition.
- [ ] Global `:focus-visible` ring. Never `outline: none`.
- [ ] `prefers-reduced-motion` branch stubbed for every animation added later.

**Group 2 — the Bracket**
- [ ] `<Bracket state="solid | dashed | open" size="card | row | detail" />`.
- [ ] Solid via CSS borders; dashed and open via inline SVG with explicit `stroke-dasharray` and corner-anchored path start (§7.4).
- [ ] `border-radius: 0` asserted, with a unit test or lint rule if practical.
- [ ] Nav corner-tick fragment variant (§7.5).
- [ ] **Guard:** the component is used in exactly three places (§7.6). Anything else is a review reject.

**Group 3 — Opportunity Card**
- [ ] `<OpportunityCard density="lead | row" />` covering all four state variants (§8.5).
- [ ] Fixed 76px verdict slot — alignment holds across 2-digit, 3-digit, `TEST`, and empty.
- [ ] `<ConfidenceIndicator />` with the word always rendered and the `NOT AVAILABLE` variant.
- [ ] Score and confidence physically separated; no shared container, no shared colour.
- [ ] Optional source-ledger bar behind a flag (ship v1 without it).
- [ ] Production estimate omitted entirely when absent, separator included (§17 Q10).
- [ ] `EXPERIMENT_ONLY` renders `TEST` in Ember mono in the verdict slot (§17 Q2).
- [ ] Null confidence can never reach the `EARLY` branch (§17 Q9) — assert it in code.

**Group 4 — Today**
- [ ] Section rules with mono labels, dashed rule for `WORTH TESTING`.
- [ ] State grouping and ordering per §5.3; `INSUFFICIENT_EVIDENCE` collapsed by default, expanded when it is the only group.
- [ ] Density check on a real 390 × 844 device: lead card fully in fold, second card's top edge visible.
- [ ] Skeletons: three row skeletons, no lead skeleton, no bracket.

**Group 5 — Detail and its three states**
- [ ] Verdict header with the vertical rule separating score from confidence.
- [ ] Sticky action bar; per-state primary actions per §11.2. **No disabled Build button.**
- [ ] Experiment definition grid; hypothesis breaks the grid; `UNKNOWN` treatment for sample target.
- [ ] Control / Variant 2-up with solid vs dashed borders.
- [ ] `MISSING EVIDENCE` + `BLOCKED DIMENSIONS` + conditional `NEXT LEARNING OPPORTUNITY`.
- [ ] **Assert:** no `--hl-fail` token resolves anywhere on the insufficient-evidence screen.

**Group 6 — Why This? and citations**
- [ ] Claim row with source tokens; dashed token border for inference.
- [ ] Source-class group component with locked order and rule-style markers (§9.2, §9.3).
- [ ] Citation bottom sheet with the frozen snapshot well.
- [ ] **Assert:** no refresh control, no relative timestamps, no live indicator anywhere in citation UI.
- [ ] Reuse the same group component on Evidence review, **read-only** (§17 Q8).

**Group 7 — Build**
- [ ] Build shell: step header as a tablist, sticky footer, tabs hidden.
- [ ] All build content **read-only** — no caret, no `contenteditable`, no edit affordance (§17 Q4).
- [ ] Hooks: three equal-weight variants, `Use` selection, **no ranking language**.
- [ ] Script: role-coded segments, on-screen text in mono, `--t-script` 16/26.
- [ ] `Supported by N sources` as a real `<button>` with dotted underline + mono token + sheet/popover.
- [ ] Shot list: index column, spine rule, sub-rows. Check-off column **only if the server persists it**, otherwise omitted (§17 Q6).
- [ ] Version selector + version sheet + `REGENERATED` chips; per-step regeneration that preserves other steps.

**Group 8 — loading and failure**
- [ ] The scan (one at a time, ever).
- [ ] Build loader: **§13.5a single `BUILDING` row is the default**; the §13.5b phase list only if the endpoint already emits real events (§17 Q5). No timer-driven phases.
- [ ] Bracket assembly, once, reduced-motion disabled.
- [ ] Five failure states per §13.7 — state 5 (`BLOCKED`) in **neutral** chrome.
- [ ] Partial failure preserves completed steps.

**Group 9 — QA gates before design sign-off**
- [ ] Screenshot every state in **greyscale**: all four card states remain distinguishable.
- [ ] Every screen at 200% text zoom without clipping.
- [ ] Full keyboard traversal of Today → Detail → Why This? → Citation → Build.
- [ ] Both themes, real device, particular attention to the light-mode open bracket.
- [ ] `prefers-reduced-motion: reduce` — confirm zero information loss.
- [ ] Grep the built CSS for hard-coded hex values outside the token file: expect zero.
- [ ] Walk §17.2 against the real read model and confirm each gated element renders its
      *absent* form when the field is missing — the absent path is the one that ships wrong
      most easily, because it only appears with sparse data.

---

## 19. Placeholder content notice

Every value in this document and in `design/hooklab/hl014-contact-sheet.html` —
scores (`82`, `61`), counts (`4 SOURCES`), titles, hypotheses, hook text, script copy, shot
descriptions, source names, publishers and dates — is **SAMPLE UI CONTENT**, written to
demonstrate layout, wrapping, density and truncation at realistic lengths. None of it is
server data, and none of it should ship. Strings marked **[COPY — needs approval]** are
language *directions* for founder review, not final product copy.
