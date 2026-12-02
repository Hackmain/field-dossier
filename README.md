<p align="center">
  <img src="assets/logo.png" width="160" alt="Field Dossier logo" />
</p>

# Field Dossier — Editorial Web Design skill

A Qwen Code skill that teaches agents to build websites that **don't look AI-generated**.

It captures the exact technique used to redesign the
[hackmain.github.io](https://hackmain.github.io/) portfolio (Nov 2026): replace the default
neon/glass/gradient "AI dashboard" aesthetic with a concrete **print/editorial identity** —
paper + ink, semantic color, hairline layout, print physics (solid offset shadows, physical
press states), paper grain, one ink anchor block, and a warm "night edition" dark mode.

## What's inside

```
field-dossier/
├── qwen-extension.json
├── skills/field-dossier/
│   ├── SKILL.md                      # the technique: banned defaults, 8 steps, verification checklist
│   └── references/design-system.md   # complete worked system: light/dark tokens + component CSS
├── assets/                           # logo + listing previews (light & night editions)
├── LICENSE                           # MIT
└── README.md
```

## Preview

The reference system in production — paper edition and night edition:

| Paper edition | Night edition |
| --- | --- |
| ![Paper edition](assets/preview-light.png) | ![Night edition](assets/preview-dark.png) |

- **SKILL.md** — the generic method. Pick a subject-rooted document metaphor (dossier, ledger,
  field guide, broadsheet, lab notebook…), derive a semantic palette, use a serif/sans/mono
  typography trio, let hairlines carry the layout, apply print physics, add restrained texture
  and one slow ambient motion, then verify light/dark + mobile/PC + reduced motion.
- **references/design-system.md** — the full "FIELD DOSSIER" implementation extracted from the
  portfolio: every CSS token (paper + night editions), graph-paper grid, SVG grain, identity
  strip, cards, buttons, badges, editorial stats band, timeline, terminal ink block, nav,
  reveal, marginalia. Copy-paste ready.

## Install (Qwen Code)

```bash
git clone https://github.com/Hackmain/field-dossier.git
qwen extensions link ./field-dossier
```

Restart Qwen Code if the skill isn't visible in the current session. Then just ask for a site
("build me a portfolio that doesn't look AI-generated") — the skill triggers on design/build
requests, or invoke it explicitly.

### Use as a plain personal skill (no extension)

Copy the skill folder into your personal skills directory:

```bash
cp -r field-dossier/skills/field-dossier ~/.qwen/skills/
```

The same `SKILL.md` format also works with Claude Code personal skills
(`~/.claude/skills/field-dossier/`).

## Why this exists

Most AI-built sites look identical: neon glow, glass cards, aurora backgrounds, gradient
headlines, Inter everywhere. They look alike because they have **no identity** — the same
"modern UI" defaults regardless of subject. This skill encodes the opposite approach, proven
on a real production site: give the page one concrete print/document identity rooted in its
subject, make every color mean something, and let hairlines, paper texture, and print physics
carry the design. The result reads as hand-crafted editorial work, not a generated template.

## Live reference

The technique in production: <https://hackmain.github.io/> — editorial dossier redesign with
dark mode ("night edition") and a Learning Wing page.

## Author & copyright

Created by **Yousef Khudher** ([@Hackmain](https://github.com/Hackmain)) — purple team
specialist. The reference system was extracted from his portfolio redesign (Nov 2026).

Copyright © 2026 Yousef Khudher (Hackmain). Released under the **MIT License** — use it,
fork it, ship sites with it; keep the copyright notice.