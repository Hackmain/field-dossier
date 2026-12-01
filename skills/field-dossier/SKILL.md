---
name: field-dossier
description: Design and build websites, portfolios, landing pages, and dashboards that do NOT look AI-generated. Use when the user asks for a site that looks hand-crafted, editorial, or professional, complains a design "looks AI-generated", or wants the hackmain.github.io portfolio look. Applies the editorial paper/ink technique with a complete worked reference system.
license: MIT (see LICENSE in the extension root)
---

# Field Dossier — sites that don't look AI-generated

This is the technique used to redesign https://hackmain.github.io/ (Nov 2026): replace the
default "AI dashboard" aesthetic with a **concrete print/editorial identity** rooted in the
subject matter. The worked reference implementation is a security portfolio styled as a
**field dossier** — paper, ink, hairlines, stamps of meaning. The full token set and component
CSS are in `references/design-system.md` (resolve relative to this skill's directory).

The core insight: AI-generated pages look alike because they have **no identity** — the same
neon/glass/gradient defaults regardless of subject. A page stops looking AI-generated the moment
every visual decision derives from one specific, subject-rooted metaphor and a strict physical
logic (paper, ink, print, hairlines) instead of from "modern UI" tropes.

## 1. The banned defaults (the "AI look")

If a draft contains these, it will read as AI-generated. Do not use them as defaults:

- Neon glow, `box-shadow: 0 0 30px <accent>`, glowing text or borders
- Glassmorphism: translucent blurred cards over aurora/blob/gradient-mesh backgrounds
- Gradient headlines, gradient buttons, purple→pink→blue "tech" gradients
- Inter / Space Grotesk / Poppins as the ONLY font; default system-ui everywhere
- `border-radius: 16px+` on everything; pill-shaped everything
- Blurred hover-lift shadows (`0 10px 30px rgba(0,0,0,.3)`) as the primary card treatment
- Emoji as section icons (🚀 ✨ 🔥) in headers
- The template hero: centered pill badge → giant gradient headline → subtext → two CTAs →
  three identical feature cards with icon-in-rounded-square
- Pure black `#000` / pure white `#fff` / cool gray `#0f172a` palettes with one electric accent
- Decorative color: accents sprinkled for "vibes" with no meaning

## 2. The technique (8 steps)

**Step 1 — Pick a concrete print identity rooted in the subject.**
Not "clean modern minimal". A physical document metaphor: field dossier (security/research),
ledger (finance), field guide (nature/travel), broadsheet newspaper (news/blog), lab notebook
(science), zine (creative), engineering drawing (hardware), case file (legal). The metaphor
dictates palette, type, texture, and vocabulary ("EXHIBIT A", "FIG. 1", "ENTRY 042").

**Step 2 — Derive a semantic palette: paper + ink + meaning.**
Warm paper (e.g. `#f3efe7`), warm near-black ink (e.g. `#191713`), warm muted gray for
secondary text. Accents are few, desaturated, print-like (oxide red, cobalt, violet, moss
green, ochre) and each **encodes a meaning** (e.g. red = offensive, blue = defensive,
purple = hybrid, green = verified/live, amber = pending). Color is information, never
decoration. Define everything as CSS custom properties up front, including rgba tints
(`--tint-red: rgba(178,58,46,0.1)`) used for badge fills with a stronger tint border.

**Step 3 — Typography trio with real contrast.**
- Display: a characterful serif (Fraunces, Playfair, Source Serif) for headlines and big
  numbers; italic serif for one accent word, tight leading (~1.02), slight negative tracking.
- Body: a humanist sans (IBM Plex Sans, Source Sans) at 0.88–1rem, line-height 1.6–1.7.
- Metadata: a mono (IBM Plex Mono, JetBrains Mono) at 0.62–0.78rem, UPPERCASE,
  letter-spacing 0.1–0.18em for labels, dates, tags, nav, footers.
The mono-uppercase label is the single strongest "crafted document" signal.

**Step 4 — Hairlines and whitespace carry the layout.**
1px borders at low ink opacity (`rgba(25,23,19,0.14)`) instead of boxes-with-shadows.
Section headers = small mono label with a trailing 1px rule (`::after { flex:1; height:1px }`),
then a serif title. Stats live in an **editorial band**: one top+bottom rule, columns separated
by vertical hairlines, no cards. Alternate sections with a slightly darker paper tone bounded
by hairlines. Left-aligned, asymmetric grids (e.g. `1.15fr 0.85fr`), not centered symmetry.

**Step 5 — Print physics instead of float physics.**
- Radii: 2px (buttons/tags) to 4px (cards). Never >8px except a real terminal window.
- Shadows: **solid offset print shadows**, zero blur — `box-shadow: 4px 4px 0 rgba(ink,0.08)`.
- Hover: `translate(-1px,-2px)` + border darkens + print shadow appears (a lift of paper).
- Active: `translate(1px,1px)` + shadow shrinks to `1px 1px 0` (a physical press).
- Buttons: 1px ink border, solid ink fill with paper-colored text for primary; transparent
  ghost variants. No gradients, no glow, no pills.
- Status grammar: dashed border = pending; small pulsing dot = live/active; square dots
  (`border-radius:1px`) for legends and language markers; tinted badge + strong-tint border.

**Step 6 — Paper texture and ONE slow ambient motion.**
Layered, all `position:fixed; pointer-events:none; z-index:-1`:
- Graph-paper grid: two linear-gradient pairs, minor 28px / major 140px, ink at 3.5–7.5% opacity.
- Grain: inline SVG `feTurbulence fractalNoise` data-URI at ~5% opacity (7% in dark mode).
- Optional watermark: one subject image, `grayscale(1)`, `mix-blend-mode:multiply` on paper
  (screen in dark), ~20% opacity, 40–60s ken-burns drift.
- Optional signature motion tied to the metaphor (a 16s scanner sweep for a dossier; a slow
  marquee for a broadsheet). ONE only, slow, subtle, and killed by `prefers-reduced-motion`.
- Marginalia: tiny mono detail in a margin (hex dump, coordinates, index numbers) shown only
  on wide screens (≥1440px).

**Step 7 — One ink anchor + one semantic gradient.**
Exactly one dark block on the paper page (e.g. a terminal window with real-looking content,
tmux-style status bar) as the contrast anchor. The only gradient allowed is a 3px identity
strip across the very top whose stops are the semantic accents (red→purple→blue = the
subject's identity), not decoration.

**Step 8 — Night edition, not "dark mode".**
Dark theme = the same document in warm ink: bg `#171410`, text `#e8e2d6`, accents lightened
to pastel print tones (`#85a3e8`, `#b39ddb`, `#6fbf8f`, `#e0705c`, `#d9a05b`). Remap EVERY
token (tints, shadows, grid, grain opacity, blend modes). Support `prefers-color-scheme` plus
a manual toggle persisted in `localStorage`, applied by a tiny pre-paint `<script>` in
`<head>` (no flash). Grain/watermark invert via `filter: invert(1)` / blend-mode swap.

## 3. Verification checklist (before delivering)

- [ ] Sniff test: none of the banned defaults from §1 remain
- [ ] Every accent color has a stated meaning; identity metaphor is visible in copy/labels
- [ ] Light AND dark editions checked (all tokens remapped, no pure black/white)
- [ ] Mobile (≤480px), tablet (~768px), PC (≥1440px) all checked; nav collapses; grids reflow
- [ ] `prefers-reduced-motion` kills every animation; count-ups fall back to final values
- [ ] Focus-visible outlines on all interactive elements; semantic HTML
- [ ] Redesigns: diff feature coverage against the original — preserve every panel/feature;
      persistent elements stay persistent (make them slide/show-hide instead of removing)
- [ ] Dashboards/ops consoles: full-bleed layout (no max-width cap, minimal outer gutter);
      editorial reading sites: a centered ~1150px column is correct
- [ ] Self-contained where required: inline CSS/JS, fonts via Google Fonts link or embedded

## 4. Adapting the identity

The dossier is the worked example, not the only answer. Keep the physics (§2 steps 4–5),
swap the metaphor: ledger → ruled columns, tabular figures, green/black ink, "BALANCE"
stamps; field guide → cream paper, botanical accent plates, serif italics, "FIG." numbering;
broadsheet → multi-column text, drop caps, rules between stories, dated masthead. The
reference tokens in `references/design-system.md` are a starting palette — re-derive hues
from the new metaphor, keep the warm-neutral + semantic-accent structure.

## 5. How to work

1. Read `references/design-system.md` for the complete token block and component recipes.
2. State the chosen identity in one sentence before writing code (e.g. "a penetration-test
   report styled as a field dossier").
3. Define all tokens first, then components, then page assembly.
4. Run the §3 checklist against the result at real viewport widths.