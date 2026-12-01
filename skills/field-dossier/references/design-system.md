# FIELD DOSSIER — complete reference system

Extracted from the hackmain.github.io portfolio redesign (Nov 2026). This is the worked
implementation of the technique in SKILL.md: an editorial paper/ink system where color
encodes meaning and hairlines + whitespace carry the layout. Copy the token block, then
build components from the recipes. Adapt hues/names to your subject's metaphor.

Fonts (Google Fonts):

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400..700;1,9..144,400..700&family=IBM+Plex+Sans:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
```

- Display serif: `'Fraunces', Georgia, serif` — headlines, big numbers; italic for accent words
- Body sans: `'IBM Plex Sans', 'Segoe UI', system-ui, sans-serif`
- Metadata mono: `'IBM Plex Mono', monospace` — UPPERCASE, letter-spacing 0.1–0.18em

## 1. Tokens — paper edition (light)

Identity example: red (offensive) × blue (defensive) = purple (hybrid).

```css
:root {
  --bg: #f3efe7;            /* warm paper */
  --bg2: #ece7db;           /* alternate section paper */
  --surface: #faf7f0;       /* card surface */
  --surface2: #e7e1d3;
  --accent: #2f56b0;        /* cobalt — meaning: defensive */
  --accent2: #6b46b0;
  --green: #2e7d4f;         /* moss — verified / live */
  --red: #b23a2e;           /* oxide — offensive */
  --orange: #b23a2e;
  --text: #191713;          /* warm ink */
  --muted: #6d675c;
  --border: rgba(25,23,19,0.14);
  --border2: rgba(25,23,19,0.28);
  --amber: #a06a1c;         /* ochre — pending */
  --purple: #6b46b0;        /* violet — hybrid */
  --ink: #191713;
  --paper: #f3efe7;
  --card: #faf7f0;
  --hairline: rgba(25,23,19,0.14);
  --print-shadow: 4px 4px 0 var(--shadow-print);

  --nav-bg: rgba(243,239,231,0.92);
  --nav-bg-solid: rgba(243,239,231,0.98);
  --term-bg: #171512;       /* the one ink block */
  --term-bar: #201d18;
  --term-border: #171512;
  --grain-o: 0.05;
  --grid: rgba(25,23,19,0.045);
  --grid-strong: rgba(25,23,19,0.075);
  --mask-o: 0.22;
  --sweep: rgba(47,86,176,0.07);
  --sweep-line: rgba(47,86,176,0.22);
  --hex-o: 0.7;
  --selection: rgba(107,70,176,0.22);
  --shadow-ink: rgba(25,23,19,0.2);
  --shadow-ink-hover: rgba(25,23,19,0.25);
  --shadow-soft: rgba(25,23,19,0.12);
  --shadow-print: rgba(25,23,19,0.08);
  --shadow-purple: rgba(107,70,176,0.2);
  --tint-ink: rgba(25,23,19,0.07);
  --tint-green: rgba(46,125,79,0.08);
  --tint-green-strong: rgba(46,125,79,0.35);
  --tint-purple: rgba(107,70,176,0.1);
  --tint-purple-strong: rgba(107,70,176,0.35);
  --tint-red: rgba(178,58,46,0.1);
  --tint-blue: rgba(47,86,176,0.1);
  --tint-blue-strong: rgba(47,86,176,0.3);
  --tint-amber: rgba(160,106,28,0.08);
  --tint-amber-strong: rgba(160,106,28,0.4);
  color-scheme: light;
}
```

## 2. Tokens — night edition (dark)

Same document, warm ink instead of paper. Remap EVERY token. Apply via
`@media (prefers-color-scheme: dark) { :root:not([data-theme]) { ... } }` AND
`:root[data-theme="dark"] { ... }` (identical bodies) so the manual toggle wins.

```css
:root[data-theme="dark"] {
  --bg: #171410;
  --bg2: #1d1915;
  --surface: #201c17;
  --surface2: #2a251e;
  --accent: #85a3e8;
  --accent2: #b39ddb;
  --green: #6fbf8f;
  --red: #e0705c;
  --orange: #e0705c;
  --text: #e8e2d6;
  --muted: #a89f8f;
  --border: rgba(232,226,214,0.14);
  --border2: rgba(232,226,214,0.3);
  --amber: #d9a05b;
  --purple: #b39ddb;
  --ink: #e8e2d6;
  --paper: #171410;
  --card: #201c17;
  --hairline: rgba(232,226,214,0.14);
  --print-shadow: 4px 4px 0 var(--shadow-print);
  --nav-bg: rgba(23,20,16,0.92);
  --nav-bg-solid: rgba(23,20,16,0.98);
  --term-bg: #0f0d0a;
  --term-bar: #171310;
  --term-border: rgba(232,226,214,0.15);
  --grain-o: 0.07;
  --grid: rgba(232,226,214,0.035);
  --grid-strong: rgba(232,226,214,0.06);
  --mask-o: 0.3;
  --sweep: rgba(133,163,232,0.06);
  --sweep-line: rgba(133,163,232,0.18);
  --hex-o: 0.75;
  --selection: rgba(179,157,219,0.3);
  --shadow-ink: rgba(0,0,0,0.5);
  --shadow-ink-hover: rgba(0,0,0,0.6);
  --shadow-soft: rgba(0,0,0,0.35);
  --shadow-print: rgba(0,0,0,0.3);
  --shadow-purple: rgba(179,157,219,0.25);
  --tint-ink: rgba(232,226,214,0.08);
  --tint-green: rgba(111,191,143,0.1);
  --tint-green-strong: rgba(111,191,143,0.4);
  --tint-purple: rgba(179,157,219,0.12);
  --tint-purple-strong: rgba(179,157,219,0.45);
  --tint-red: rgba(224,112,92,0.12);
  --tint-blue: rgba(133,163,232,0.12);
  --tint-blue-strong: rgba(133,163,232,0.4);
  --tint-amber: rgba(217,160,91,0.12);
  --tint-amber-strong: rgba(217,160,91,0.5);
  color-scheme: dark;
}
:root[data-theme="dark"] body::before { filter: invert(1); }
```

Pre-paint theme script (first thing in `<head>`, prevents flash):

```html
<script>try{var t=localStorage.getItem('theme');if(t==='dark'||t==='light')document.documentElement.setAttribute('data-theme',t);}catch(e){}</script>
```

Toggle handler: set/remove `data-theme` on `document.documentElement`, persist to
`localStorage`, swap sun/moon icon via an `.is-dark` class.

## 3. Base sheet — grid, grain, identity strip

```css
* { margin: 0; padding: 0; box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  background-color: var(--bg);
  background-image:
    linear-gradient(var(--grid) 1px, transparent 1px),
    linear-gradient(90deg, var(--grid) 1px, transparent 1px),
    linear-gradient(var(--grid-strong) 1px, transparent 1px),
    linear-gradient(90deg, var(--grid-strong) 1px, transparent 1px);
  background-size: 28px 28px, 28px 28px, 140px 140px, 140px 140px;
  background-attachment: fixed;
  color: var(--text);
  font-family: 'IBM Plex Sans', 'Segoe UI', system-ui, sans-serif;
  line-height: 1.6;
  overflow-x: hidden;
}
/* paper grain — inline SVG noise, no asset needed */
body::before {
  content: ''; position: fixed; inset: 0; z-index: -1; pointer-events: none; opacity: var(--grain-o);
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2'/%3E%3C/filter%3E%3Crect width='160' height='160' filter='url(%23n)'/%3E%3C/svg%3E");
}
/* identity strip: the ONLY gradient — semantic stops, 3px, top of page */
body::after {
  content: ''; position: fixed; top: 0; left: 0; right: 0; height: 3px; z-index: 200; pointer-events: none;
  background: linear-gradient(90deg, var(--red) 0%, var(--purple) 50%, var(--accent) 100%);
}
::selection { background: var(--selection); }
a:focus-visible, button:focus-visible { outline: 2px solid var(--accent); outline-offset: 3px; border-radius: 2px; }
```

Optional watermark (any subject image, grayscale, multiply on paper / screen in dark):

```css
.bg-mask {
  position: fixed; inset: 64px -4% -4%; z-index: -1; pointer-events: none;
  background: url('your-image.jpg') center top / cover no-repeat;
  opacity: var(--mask-o); filter: grayscale(1); mix-blend-mode: multiply;
  animation: maskdrift 46s ease-in-out infinite alternate;
}
@keyframes maskdrift { from { transform: scale(1.02) translate(0,0); } to { transform: scale(1.1) translate(-1.2%,1%); } }
:root[data-theme="dark"] .bg-mask { mix-blend-mode: screen; filter: grayscale(1) brightness(1.15); }
```

Optional signature motion — ONE slow ambient pass (dossier = scanner sweep):

```css
.bg-sweep { position: fixed; inset: 0; z-index: 60; pointer-events: none; overflow: hidden; }
.bg-sweep::before {
  content: ''; position: absolute; left: 0; right: 0; top: 0; height: 170px;
  background: linear-gradient(to bottom, transparent 0%, var(--sweep) 42%, var(--sweep-line) 50%, var(--sweep) 58%, transparent 100%);
  animation: sweep 16s linear infinite;
}
@keyframes sweep { from { transform: translateY(-180px); } to { transform: translateY(100vh); } }
```

Reduced-motion kill switch (mandatory):

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
  .bg-mask, .bg-sweep { animation: none; }
  .bg-sweep { display: none; }
}
```

## 4. Section scaffolding

```css
section { padding: 5rem 2rem; }
.alt-bg { background: var(--bg2); border-top: 1px solid var(--hairline); border-bottom: 1px solid var(--hairline); }
.container { max-width: 1150px; margin: 0 auto; }   /* editorial sites; dashboards go full-bleed */
.section-label {
  display: flex; align-items: center; gap: 0.9rem;
  font-family: 'IBM Plex Mono', monospace; font-size: 0.72rem; color: var(--muted);
  letter-spacing: 0.18em; text-transform: uppercase; margin-bottom: 0.5rem;
}
.section-label::after { content: ''; flex: 1; height: 1px; background: var(--hairline); }
.section-title {
  font-family: 'Fraunces', Georgia, serif;
  font-size: clamp(1.7rem, 3.4vw, 2.3rem); font-weight: 550; letter-spacing: -0.01em;
  margin-bottom: 3rem; color: var(--ink);
}
.section-title span { font-style: italic; color: var(--purple); }
```

Hero headline pattern:

```css
.hero h1 {
  font-family: 'Fraunces', Georgia, serif;
  font-size: clamp(3rem, 6.5vw, 5rem); font-weight: 560; line-height: 1.02;
  letter-spacing: -0.02em; color: var(--ink);
}
.hero h1 .accent { font-style: italic; color: var(--purple); }
```

## 5. Cards — print physics

```css
.card {
  position: relative; background: var(--card); border: 1px solid var(--hairline);
  border-radius: 4px; padding: 1.4rem;
  transition: transform 0.15s ease, box-shadow 0.15s ease, border-color 0.15s ease;
}
.card:hover { transform: translate(-1px,-2px); border-color: var(--border2); box-shadow: var(--print-shadow); }
.card.feat { border-left: 3px solid var(--ink); }        /* featured = heavier rule */
.card.pending { border-style: dashed; border-color: var(--tint-amber-strong); }  /* dashed = pending */
```

Grids: `repeat(auto-fill, minmax(280–320px, 1fr))`, gap 1–1.4rem. No blurred shadows anywhere.

## 6. Buttons — ink + offset shadow + physical press

```css
.btn {
  display: inline-flex; align-items: center; gap: 0.55rem;
  padding: 0.75rem 1.4rem; border-radius: 2px;
  font-family: 'IBM Plex Sans', system-ui, sans-serif; font-size: 0.85rem; font-weight: 600;
  text-decoration: none; cursor: pointer; border: 1px solid var(--ink);
  transition: transform 0.15s ease, box-shadow 0.15s ease, background 0.15s ease, color 0.15s ease, border-color 0.15s ease;
}
.btn-primary { background: var(--ink); color: var(--paper); box-shadow: 3px 3px 0 var(--shadow-ink); }
.btn-primary:hover { transform: translate(-1px,-1px); box-shadow: 4px 4px 0 var(--shadow-ink-hover); }
.btn-primary:active { transform: translate(1px,1px); box-shadow: 1px 1px 0 var(--shadow-ink); }
.btn-ghost { background: transparent; color: var(--ink); border-color: var(--border2); }
.btn-ghost:hover { border-color: var(--ink); transform: translate(-1px,-1px); box-shadow: 4px 4px 0 var(--shadow-soft); }
.btn-ghost:active { transform: translate(1px,1px); box-shadow: 1px 1px 0 var(--shadow-soft); }
```

## 7. Tags, badges, status grammar

```css
.tag {
  display: inline-flex; align-items: center; gap: 0.4rem;
  border-radius: 2px; padding: 0.3rem 0.8rem;
  font-family: 'IBM Plex Mono', monospace; font-size: 0.68rem; font-weight: 500;
  letter-spacing: 0.12em; text-transform: uppercase;
}
.tag-live { background: var(--tint-green); border: 1px solid var(--tint-green-strong); color: var(--green); }
.tag-live::before { content: ''; width: 6px; height: 6px; border-radius: 50%; background: var(--green); animation: pulse 2s infinite; }
.tag-neutral { background: transparent; border: 1px solid var(--border2); color: var(--muted); }
@keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.3} }
```

Badge recipe: tint fill + strong-tint 1px border + semantic text color, mono 0.62rem uppercase.
Legend/language dots are SQUARE: `width:9px; height:9px; border-radius:1px`.
Status dot before verified items: 5px circle in `--green`; pending = `--amber` + pulse.

## 8. Editorial stats band (no cards)

```css
.stats-bar {
  display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 0;
  border-top: 1px solid var(--border2); border-bottom: 1px solid var(--border2);
}
.stat-card { padding: 1.4rem 1.2rem; text-align: left; border-left: 1px solid var(--hairline); }
.stat-card:first-child { border-left: none; }
.stat-number { font-family: 'Fraunces', Georgia, serif; font-size: 2.3rem; font-weight: 600; color: var(--ink); line-height: 1.1; }
.stat-label { font-family: 'IBM Plex Mono', monospace; font-size: 0.66rem; color: var(--muted); margin-top: 0.45rem; letter-spacing: 0.1em; text-transform: uppercase; }
@media(max-width:768px){
  .stats-bar { grid-template-columns: repeat(2, 1fr); }
  .stat-card { border-left: none; border-top: 1px solid var(--hairline); }
  .stat-card:nth-child(-n+2) { border-top: none; }
  .stat-card:nth-child(even) { border-left: 1px solid var(--hairline); }
}
```

All stat numbers stay ink-colored — the band's rules provide structure, not color.

## 9. Timeline (experience / history)

```css
.timeline { position: relative; padding-left: 2rem; }
.timeline::before { content: ''; position: absolute; left: 0; top: 6px; bottom: 6px; width: 1px; background: var(--border2); }
.tl-item { position: relative; margin-bottom: 2.5rem; }
.tl-item::before {
  content: ''; position: absolute; left: -2.42rem; top: 6px;
  width: 9px; height: 9px; border-radius: 1px;           /* square marker */
  background: var(--accent); border: 2px solid var(--bg);
}
.tl-item.t-red::before { background: var(--red); }        /* marker color = semantic category */
.tl-company { font-family: 'IBM Plex Mono', monospace; font-size: 0.7rem; color: var(--muted); text-transform: uppercase; letter-spacing: 0.14em; }
.tl-role { font-weight: 700; font-size: 1rem; color: var(--ink); }
.tl-date { font-size: 0.78rem; color: var(--muted); font-family: 'IBM Plex Mono', monospace; }
```

Add a mono uppercase legend with square swatches explaining the marker colors.

## 10. The ink anchor — terminal block

The single dark element on the paper page. Real-looking content only (actual commands,
actual output), tmux-style status bar, macOS dots. Radius 8px is allowed HERE only.

```css
.terminal {
  background: var(--term-bg); border: 1px solid var(--term-border); border-radius: 8px;
  overflow: hidden; box-shadow: 0 20px 45px var(--shadow-soft);
}
.term-bar { display: flex; align-items: center; gap: 0.45rem; padding: 0.6rem 0.9rem; background: var(--term-bar); border-bottom: 1px solid rgba(232,226,214,0.12); }
.term-dot { width: 11px; height: 11px; border-radius: 50%; }
.term-dot.red { background: #ff5f57; } .term-dot.yellow { background: #febc2e; } .term-dot.green { background: #28c840; }
.term-body { font-family: 'IBM Plex Mono', monospace; font-size: 0.78rem; line-height: 1.7; padding: 0.9rem 1rem; color: #c9c2b2; }
.term-tmux { display: flex; border-top: 1px solid rgba(232,226,214,0.12); font-family: 'IBM Plex Mono', monospace; font-size: 0.64rem; background: #10100d; color: #a89f8f; }
.term-tmux .seg { padding: 0.32rem 0.6rem; }
.term-tmux .seg-index { background: #6fbf8f; color: #10100d; font-weight: 700; }
.term-cursor { display: inline-block; width: 7px; height: 1em; background: #7da87b; animation: blink 1s step-end infinite; }
@keyframes blink { 0%,100%{opacity:1} 50%{opacity:0} }
```

Terminal syntax colors (fixed, both themes): prompt `#d9a05b`, user/ok `#6fbf8f`,
path/string `#85a3e8`, flags `#d9a05b`, output `#a89f8f`, command `#e8e2d6`.

## 11. Nav + reveal

```css
nav {
  position: fixed; top: 3px; left: 0; right: 0; z-index: 100;
  display: flex; justify-content: space-between; align-items: center;
  padding: 0.9rem 2.5rem; background: var(--nav-bg);
  backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--hairline);
}
.nav-logo { font-family: 'Fraunces', Georgia, serif; font-style: italic; font-weight: 600; font-size: 1.05rem; color: var(--ink); text-decoration: none; }
.nav-links a {
  padding: 0.45rem 0.85rem; border-radius: 2px; color: var(--muted); text-decoration: none;
  font-family: 'IBM Plex Mono', monospace; font-size: 0.72rem; letter-spacing: 0.14em; text-transform: uppercase;
}
.nav-links a:hover, .nav-links a.active { color: var(--ink); }
```

(The nav blur is the ONE sanctioned glass surface — a functional sticky bar over paper, not a card aesthetic.)
Mobile ≤768px: hamburger (3×2px bars animating to X), full-width dropdown with hairline-separated rows.

Scroll reveal — subtle, once:

```css
.reveal { opacity: 0; transform: translateY(16px); transition: opacity 0.6s ease, transform 0.6s ease; }
.reveal.visible { opacity: 1; transform: translateY(0); }
```

IntersectionObserver adds `.visible`. Count-up numbers must render their final value
immediately if JS/observer fails or reduced motion is on.

## 12. Footer + marginalia

```css
footer { border-top: 1px solid var(--hairline); padding: 2rem; text-align: center; color: var(--muted); font-size: 0.78rem; font-family: 'IBM Plex Mono', monospace; }
```

Wide-screen marginalia (≥1440px only): a fixed right-margin column, 9.5rem wide, mono
0.66rem, line-height 2, muted color, ~70% opacity, containing subject-appropriate detail
(hex dump for a dossier; index numbers for a ledger). Slow 90s scroll loop, killed by
reduced motion. `display:none` below 1440px.