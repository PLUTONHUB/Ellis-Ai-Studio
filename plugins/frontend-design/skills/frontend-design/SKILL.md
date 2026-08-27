---
name: frontend-design
description: Ellis AI Studio's frontend design system. Read this BEFORE writing or editing any UI in this repo — a route under src/routes/, a component under src/components/, or a stylesheet under src/styles/system/. Covers the design tokens, the layout primitives, the composition language (rules and rails, not cards), the two motion systems, form and status patterns, and the accessibility floor. Triggers on: new page, new section, new component, restyling, "make this look right", "match the site", landing page, hero, form, dashboard panel, CSS change, adding a colour, adding a font, spacing or type decisions.
---

# Frontend design — Ellis AI Studio

This site has a real design system already. Almost every UI task here is
*applying* it, not inventing something. Read `src/styles/system/tokens.css`
and `src/styles/system/base.css` before you write anything — they are short,
commented, and authoritative.

## The five rules that are never bent

1. **No raw colour values outside `tokens.css`.** No hex, `rgb()`, or named
   colours in components or in the other stylesheets. Consume a role
   (`var(--green-700)`, `var(--text-secondary)`), never a literal.
2. **No Tailwind.** The `@tailwindcss/vite` plugin is wired into
   `vite.config.ts`, but there is no Tailwind entrypoint and no utility class
   anywhere in `src/`. Styling is plain CSS in `src/styles/system/*.css`,
   consumed as semantic class names. Do not start using utility classes.
3. **No component/CSS library, no icon pack, no illustration library.**
   Diagrams are hand-built from divs and inline SVG (see
   `ConnectedSystemsDiagram` in `src/components/pages/home.tsx`).
4. **Nothing decorative that doesn't carry meaning.** Every rule, dot, numeral
   and tonal shift on this site says something. If an element is there only to
   fill space, cut it.
5. **Every new value goes in the scale.** Spacing is `--space-1..11`, type is
   the `--type-*` ramp, radius is `--radius-sm|md|lg`. Need something between
   two steps? Pick one of the steps.

## The visual argument

A warm off-white canvas carries the page. Charcoal ink — never pure black —
carries the text. A deep botanical green does almost all the accent work
(intelligence, systems, progress). Rust is the *secondary* accent, reserved
for a small number of deliberate moments; it is not a second primary.

| Role | Token | Use for |
| --- | --- | --- |
| Page floor | `--surface-canvas` | Default section background |
| Alternate floor | `--surface-canvas-alt` | Adjacent section, so they separate without a hard block |
| Panel | `--surface-raised` | Cards, inputs sitting above the canvas |
| Well | `--surface-sunken` | Recessed areas |
| Dark moment | `--surface-ink` | Footer, final CTA, the OS-flow diagram — and little else |
| Primary accent | `--green-700` | Links, labels, status, emphasis, solid buttons |
| Bright/hover | `--green-500` | Hover, focus ring, on-ink dots |
| Reserved accent | `--rust-500` | Friction markers, the hub node, one high-stakes CTA |

On an ink surface, use `.section-deep` — it already remaps labels, ledes, meta,
links and quiet buttons to the inverse palette. Don't hand-recolour children.

`em` inside a display heading is **not italic** — `base.css` overrides it to
green, weight 600. That is the sanctioned way to emphasise one word in a
headline (`It needs a better <em>system</em>.`).

## Type

Two faces, both self-hosted and preloaded in `src/routes/__root.tsx`: **Geist**
for everything editorial, **Geist Mono** for the *systemic register* — eyebrow
labels, index numerals, status, counts, metadata, timestamps. If a piece of
text is data about the page rather than the page's voice, it's mono.

Ramp, largest to smallest: `.hero-type` → `.display-xl` → `.display-l` →
`.display-m` → `.heading` → `.lede` → body → `.small` → `.label`. Every step is
a `clamp()`, so **never add responsive font-size overrides** — the scale is
already fluid.

- `.label` — mono, uppercase, `0.13em` tracking, green. The eyebrow above a
  heading. `.label-quiet` for the muted variant.
- `.meta` — mono, tabular numerals. For counts and figures that must align.
- `.lede` — the paragraph directly under a heading. Max ~46–54ch.
- Prose measure is `--measure` (64ch). Headlines get a tighter measure
  (`18ch`–`22ch`) so they break where you intend.

## Layout

```
.container         width: min(1240px, 100% - gutter*2)
.container-narrow  880px, for prose-led pages
.section           padding-block: var(--section-y)   -- the standard band
  .section-tight   shorter band
  .section-cool    canvas-alt background
  .section-warm    sunken background
  .section-deep    ink background + inverse palette
  .section-ruled   hairline top border
.stack / .stack-N  grid with a gap from the space scale
.measure           caps a text block at 64ch
```

The recurring structural device is **the left rail**: a `--rail`-wide margin
column holding an index numeral and a hairline tick, with the content offset
from it. `.page-header-inner`, `.section-head` and `.row` all share this
`grid-template-columns: var(--rail) minmax(0, 1fr)` shape, which is why the eye
lands in the same column on every page. Preserve it.

Use the React wrappers rather than re-declaring the markup:
`PageHeader`, `Section`, `SectionIntro`, `InlineMeta` in
`src/components/layout/page.tsx`; `SiteShell` in `site-shell.tsx`.

Spacing is compact and engineered — `--section-y` tops out at 112px. This is
deliberately *not* the 100vh-per-idea rhythm of a template site. Don't inflate it.

## Composition: rules, not cards

Structure comes from hairlines, tonal shifts and marginal markers. Reach for
these before inventing anything:

- `.rows` / `.row` — editorial list. Rail numeral, heading column, body column.
  `.row-link` adds the hover sweep and hairline fill.
- `.friction-grid` / `.friction-item` — dense two-up problem grid, rust dot,
  dividers instead of cards.
- `.method` / `.method-steps` — stages threaded on a hairline with dots.
- `.flow` / `.flow-node` — the six-step operating-system diagram, ink surface only.
- `.system-groups` — four outcome columns split by vertical hairlines.
- `.split` + `.split-aside` — two-column with a sticky aside.
- `.prose` — long-form; first paragraph is automatically larger and darker.
- `.pullquote` — green bar, display-m weight.
- `.teaser-band` — deliberately secondary strip, rust label.
- `.faq` — native `<details>`; the `+` rotates to `×` on open.
- `.status` — filled dot = live/shipping, `.status-pending` outlined = in
  development. This is an honesty device: use the real state, not marketing language.

If none of these fit, add a new block to the right stylesheet with a comment
explaining *what it means*, in the voice of the existing comments — they read as
design rationale, not as descriptions of the CSS.

## Motion

Two systems, kept separate on purpose. Don't mix them, and don't add a JS
animation library.

- **On-load entrance** (`.enter`, `.enter-rule`, `.enter-mask > span`) —
  time-based, so it runs everywhere. Stagger by setting the `--i` custom
  property per element: `style={{ "--i": 2 } as CSSProperties}`. Home page
  defines a `step(i)` helper for this; copy that pattern.
- **Scroll reveals** (`.reveal`, `.reveal-rule`, `.reveal-rule-y`,
  `.reveal-fade`) — native scroll timelines behind
  `@supports (animation-timeline: view())`. A browser without support renders
  the content **visible**, never stranded hidden. No JavaScript, no
  IntersectionObserver.

Durations and easings come from `--dur-*` and `--ease-*`. Every animation must
have a `prefers-reduced-motion: reduce` branch that resolves it to its final
state — check `base.css` for the existing ones before adding another.

## Forms

Use the `.form` / `.fieldset` / `.field-grid` / `.field` structure in
`content.css`. Inputs are `--surface-raised` on a `--border-strong` hairline,
48px min-height, green focus ring via `box-shadow: 0 0 0 3px var(--green-dim)`.
Required markers are `.req` (rust). Status messages use `.form-status` with
`data-tone="success | error | notice"` rather than ad-hoc colour classes.

## Accessibility floor

- `:focus-visible` is a 2px green outline at 3px offset. Never remove it.
- Interactive targets are at least ~40–44px tall; the mobile nav and footer
  links already encode this.
- Decorative rules, dots, numerals and diagrams get `aria-hidden="true"`.
  Meaningful SVG gets `role="img"` and an `aria-label`.
- `.visually-hidden` and `.skip-link` exist — use them.
- Every motion block needs its reduced-motion counterpart (see above).

## Where things go

```
src/styles/system/tokens.css   colour, type, space, radius, motion — the only place with literals
src/styles/system/base.css     reset, type classes, links, buttons, motion, a11y
src/styles/system/shell.css    header, nav, mobile overlay, footer
src/styles/system/content.css  page composition — hero, rows, method, flow, forms, FAQ
src/styles/system/audit.css    the audit report surfaces
src/styles/system/lead.css     lead intake + result surfaces
src/styles/system/console.css  the internal dashboard console
src/styles/system/jake.css     the /founders portfolio page
src/styles/system/dashboard.css utility classes the internal tools rely on
```

`tokens.css`, `base.css` and `dashboard.css` are linked globally from
`__root.tsx`. Everything else is imported by the component that needs it
(`import "~/styles/system/content.css";`) so a route only pays for what it
renders. Follow that: a new surface gets its own stylesheet, imported by its
own component — don't pile onto `base.css`.

Copy lives in `src/data/`, not inlined in components.

## Before you call it done

- No literal colour outside `tokens.css`; no Tailwind class anywhere.
- Spacing, type and radius all landed on existing scale steps.
- The left rail alignment survives at every breakpoint you touched.
- Reduced-motion resolves every new animation to its final state.
- Focus is visible on every new interactive element.
- Checked at ~1100px, ~1000px, ~900px, ~700px and ~620px — the existing
  breakpoints in `content.css`, not arbitrary new ones.
- `npm run typecheck` and `npm run build` pass.
