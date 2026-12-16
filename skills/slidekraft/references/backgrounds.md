# Backgrounds

Presentation-wide backgrounds are set in `deck.md` frontmatter, one key per slide area.
Repeat a key to stack layers; the first one listed is on top.

| Key | Applies to |
|---|---|
| `title_bg` | the title slide |
| `divider_bg` | section divider slides |
| `content_bg` | content slides (main area) |
| `aside_bg` | aside panels |
| `all_bg` | every slide |

A background layer is a **color**, a **gradient**, or an **image**:

```markdown
---
title: Caching for Fast Web Apps
title_bg: radial-gradient(#6366f133, #6366f100)
divider_bg: linear-gradient(to right, #6366f12e, #6366f100)
content_bg: images/logo.svg size=8 position=97,5
all_bg: #6366f10a
---
```

| Kind | Syntax | Notes |
|---|---|---|
| Color | `#rrggbb` or `#rrggbbaa` | fills the area |
| Linear gradient | `linear-gradient(to bottom right, #from, #to)` | direction optional: `to top`, `to right`, `to bottom left`, … (default `to bottom`) |
| Radial gradient | `radial-gradient(#from, #to)` | from the center outward |
| Conic gradient | `conic-gradient(from 45deg, #from, #to)` | angle optional |
| Image | `images/x.svg size=cover position=50,50` | `size`: `cover` (default), `contain`, or a percent of the slide; `position`: x,y percents (`0,0` = top-left) |

Gradients take exactly two hex colors. Stack layers to combine them — e.g. a corner logo
over a gradient:

```markdown
---
title: Quarterly Review
content_bg: images/logo.svg size=8 position=97,5
content_bg: linear-gradient(to bottom, #3b82f60f, #3b82f600)
---
```

Per-slide backgrounds are a SlideKraft Pro feature set in the app; deck.md doesn't offer them.

## Ask first

Only add backgrounds when the user wants them. In the planning step, offer:

1. **None** (default) — the theme alone; cleanest and always readable.
2. **Color or gradient tints** — simplest decoration: a soft gradient on the title and
   dividers, optionally a barely-there tint on content slides.
3. **Generated graphics** — abstract SVG shapes you design for the topic in the deck's
   color. Ask which style: minimal, geometric, organic, or bold.
4. **Their own images** — a brand image or logo they provide.

Don't download stock photos or images from the web — licensing is unclear.

## Readability rules

Backgrounds never change text color, and SlideKraft has a dark theme: dark text on light
slides becomes light text on dark slides. A solid light color stays light in dark mode and
hides the text. So:

- **Use transparency.** Give colors and gradients an alpha (`#rrggbbaa`): `0a`–`1a` (4–10%)
  behind text, up to `40` (25%) on title and divider slides. Fade gradients to `00` so the
  theme shows through. This tints both light and dark mode correctly.
- **Draw SVGs on a transparent canvas** — no full-bleed fill — with shapes at the edges and
  corners, away from titles and text, at low opacity (0.08–0.25).
- **Decorate the title and dividers; keep content slides plain** or nearly so — a small logo
  or a 4–6% tint — since content slides carry the reading.
- One visual motif for the whole deck; vary it only slightly between title and dividers.

## Asides

When the user wants backgrounds and the deck has aside slides, give the asides one too —
it sets the panel apart like a sidebar. Match the deck's motif and color.

- **Always use a tint** — a color or soft gradient in the deck color at 6–12% alpha. It
  marks the panel as a sidebar at any width and in both themes:

  ```markdown
  ---
  aside_bg: linear-gradient(to bottom, #6366f11f, #6366f10a)
  ---
  ```

- **An aside is a narrow, tall panel** — 30% of the slide width by default (up to 50%),
  roughly 480×900. A full-slide 1600×900 SVG gets cropped to a thin strip, so never reuse
  a slide background there.
- **Aside text fills the whole panel** (it's vertically centered), so there's no safe edge:
  every filled shape stays below 0.35 opacity. The pack script checks `aside_bg` SVGs this
  way.
- **Add an SVG only on top of the tint, and only when the user chose generated graphics**
  — best when the asides are short callouts that leave room for the motif. List the SVG
  first so it layers over the tint; if it crops oddly, the tint still carries the panel:

  ```markdown
  ---
  aside_bg: images/aside-bg.svg
  aside_bg: linear-gradient(to bottom, #6366f11f, #6366f10a)
  ---
  ```

- Design that SVG for the panel: `viewBox="0 0 480 900"` with
  `preserveAspectRatio="xMidYMid slice"`, faint shapes, motif matching the slides.
- Skip `aside_bg` when no slide has an aside (the pack script notes it has no effect).

## Designing SVG backgrounds

**Design a motif for this deck — don't copy the examples below.** They show what passes
the rules, not a menu. Draw from the topic and the user's chosen style:

| Style | Feel | Shape families |
|---|---|---|
| minimal | quiet, lots of space | a single thin line, one soft glow, a small corner mark |
| geometric | precise, technical | grids, polygons, connected nodes, concentric shapes |
| organic | soft, natural | waves, blobs, contour lines, leaf or cell forms |
| bold | confident, high-energy | large edge bands, diagonal cuts, big partial circles |

Let the topic suggest the shapes: connected nodes for networks or data, contour lines for
geography or climate, waves for oceans or sound, a fine grid for engineering, cell-like
blobs for biology, rising steps for growth or finance. Vary composition between decks —
which corners or edges, how many shapes, their scale.

The rules every background SVG must follow (the pack script checks them and warns):

- Transparent canvas — no rectangle filling the slide.
- Shapes in the text area (x 15–85%, y 20–85% of the canvas) stay below 0.35 opacity. The
  limit is only for that area: outside it — the corners, the side edges, the bottom strip —
  0.6–0.9 is fine on title and divider slides, and gives a bold style its impact.
- The check uses each shape's bounding box, so a long diagonal counts as covering everything
  between its ends. Split it or move it out of the text area rather than fading part of it.
- Use a 1600×900 canvas (16:9) with `preserveAspectRatio="xMidYMid slice"` so `size=cover`
  crops instead of distorting on other aspect ratios.
- Use the deck color's mid shade (table below; titles and other slide chrome use a darker
  one); one motif per deck, varied slightly between
  title and dividers; content slides plain or nearly so.

Raster images (PNG, JPG) can't be checked — apply the same rules by eye.

| Color | Hex | Color | Hex |
|---|---|---|---|
| red | `#ef4444` | sky | `#0ea5e9` |
| orange | `#f97316` | blue | `#3b82f6` |
| amber | `#f59e0b` | indigo | `#6366f1` |
| yellow | `#eab308` | violet | `#8b5cf6` |
| lime | `#84cc16` | purple | `#a855f7` |
| green | `#22c55e` | fuchsia | `#d946ef` |
| emerald | `#10b981` | pink | `#ec4899` |
| teal | `#14b8a6` | rose | `#f43f5e` |
| cyan | `#06b6d4` | slate / gray / neutral | `#64748b` / `#6b7280` / `#71717a` |

## Examples

### Soft corner glows (minimal)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1600 900" preserveAspectRatio="xMidYMid slice">
  <defs>
    <radialGradient id="g" cx="50%" cy="50%" r="50%">
      <stop offset="0" stop-color="#6366f1" stop-opacity="0.35"/>
      <stop offset="1" stop-color="#6366f1" stop-opacity="0"/>
    </radialGradient>
  </defs>
  <circle cx="1500" cy="80" r="520" fill="url(#g)"/>
  <circle cx="80" cy="860" r="420" fill="url(#g)"/>
</svg>
```

### Edge band (bold)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1600 900" preserveAspectRatio="xMidYMid slice">
  <path d="M0 0 H260 L120 900 H0 Z" fill="#6366f1" opacity="0.18"/>
  <path d="M0 0 H140 L40 900 H0 Z" fill="#6366f1" opacity="0.22"/>
  <path d="M1600 900 H1380 L1500 620 H1600 Z" fill="#6366f1" opacity="0.12"/>
</svg>
```

### Faint corner accent (minimal — fits content slides)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1600 900" preserveAspectRatio="xMidYMid slice">
  <circle cx="1600" cy="900" r="220" fill="none" stroke="#6366f1" stroke-width="2" opacity="0.15"/>
  <circle cx="1600" cy="900" r="160" fill="none" stroke="#6366f1" stroke-width="2" opacity="0.12"/>
</svg>
```

### Fading dot pattern (geometric)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1600 900" preserveAspectRatio="xMidYMid slice">
  <defs>
    <pattern id="dots" width="32" height="32" patternUnits="userSpaceOnUse">
      <circle cx="4" cy="4" r="2.5" fill="#6366f1"/>
    </pattern>
    <linearGradient id="fade" x1="1" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#fff" stop-opacity="1"/>
      <stop offset="0.55" stop-color="#fff" stop-opacity="0"/>
    </linearGradient>
    <mask id="m"><rect width="1600" height="900" fill="url(#fade)"/></mask>
  </defs>
  <rect width="1600" height="900" fill="url(#dots)" mask="url(#m)" opacity="0.25"/>
</svg>
```

### Aside panel: faint rings (minimal — for `aside_bg`)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 900" preserveAspectRatio="xMidYMid slice">
  <g fill="none" stroke="#6366f1" stroke-width="2" opacity="0.18">
    <circle cx="480" cy="0" r="160"/>
    <circle cx="480" cy="0" r="230"/>
    <circle cx="0" cy="900" r="140"/>
  </g>
  <circle cx="480" cy="0" r="90" fill="#6366f1" opacity="0.1"/>
</svg>
```

### Network nodes (geometric — data, networks, systems)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1600 900" preserveAspectRatio="xMidYMid slice">
  <g stroke="#6366f1" stroke-width="2" opacity="0.25">
    <line x1="1340" y1="60" x2="1480" y2="150"/>
    <line x1="1480" y1="150" x2="1560" y2="40"/>
    <line x1="1480" y1="150" x2="1420" y2="280"/>
    <line x1="1420" y1="280" x2="1560" y2="330"/>
    <line x1="60" y1="760" x2="190" y2="830"/>
    <line x1="190" y1="830" x2="120" y2="880"/>
  </g>
  <g fill="#6366f1" opacity="0.3">
    <circle cx="1340" cy="60" r="8"/>
    <circle cx="1480" cy="150" r="12"/>
    <circle cx="1560" cy="40" r="6"/>
    <circle cx="1420" cy="280" r="9"/>
    <circle cx="1560" cy="330" r="7"/>
    <circle cx="60" cy="760" r="9"/>
    <circle cx="190" cy="830" r="11"/>
    <circle cx="120" cy="880" r="6"/>
  </g>
</svg>
```

### Contour lines (organic — geography, climate, terrain)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1600 900" preserveAspectRatio="xMidYMid slice">
  <g fill="none" stroke="#6366f1" stroke-width="2" opacity="0.2">
    <path d="M1600 520 C1480 540 1400 620 1390 720 S1450 900 1450 900"/>
    <path d="M1600 600 C1510 615 1460 680 1460 760 S1500 900 1500 900"/>
    <path d="M1600 680 C1540 690 1520 740 1525 800 S1550 900 1550 900"/>
    <path d="M0 200 C120 190 210 120 230 0"/>
    <path d="M0 130 C80 125 140 80 150 0"/>
  </g>
</svg>
```

### Low-poly edge (bold — strategy, launches, growth)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1600 900" preserveAspectRatio="xMidYMid slice">
  <polygon points="1600,0 1600,420 1420,180" fill="#6366f1" opacity="0.28"/>
  <polygon points="1600,420 1420,180 1340,520" fill="#6366f1" opacity="0.16"/>
  <polygon points="1600,420 1340,520 1600,900" fill="#6366f1" opacity="0.22"/>
  <polygon points="1340,520 1600,900 1260,900" fill="#6366f1" opacity="0.12"/>
</svg>
```

### Waves (organic — oceans, sound, flow)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1600 900" preserveAspectRatio="xMidYMid slice">
  <path d="M0 790 C260 740 520 840 800 790 S1340 740 1600 790 V900 H0 Z" fill="#6366f1" opacity="0.12"/>
  <path d="M0 840 C300 800 560 880 860 840 S1360 800 1600 840 V900 H0 Z" fill="#6366f1" opacity="0.18"/>
</svg>
```
