---
name: slidekraft
description: Create SlideKraft presentations (.slides files) from Markdown, with images, grid layouts, callout boxes, asides, reveal steps, icons, math, algorithms, Mermaid diagrams, and (SlideKraft Pro) quiz/poll questions and attachments. Use when the user asks for a SlideKraft deck, a .slides file, or slides/a presentation to open in SlideKraft.
---

# SlideKraft decks

SlideKraft (https://slidekraft.com) is a Markdown presentation app. You write the deck as
one Markdown file, then pack it — with its images — into a `.slides` file the user opens
in SlideKraft with **Open Presentation**.

Never write `.slides` JSON by hand. Always write `deck.md` and run the pack script.

## Workflow

1. **Plan.** Agree on topic, audience, and rough length. Draft a section outline:
   divider slides for sections, 3–6 content slides per section. Unless the user already
   said, ask whether they want **background decoration** — none (default), color or
   gradient tints, generated graphics, or their own images — and for generated graphics,
   which style: minimal, geometric, organic, or bold (see `references/backgrounds.md`).
   Design graphics for the topic; don't reuse the reference examples as-is.
   If the deck has aside slides, give the asides a matching light tint too — plus an
   SVG layered over it only when the user chose generated graphics.
   If the user asked for quizzes, polls or resources, plan one slide per question and
   read `references/pro-content.md` before writing.
2. **Write `deck.md`** (format below) in its own folder, with images in `images/` next to it.
3. **Pack and check:**
   ```bash
   node <skill-dir>/scripts/pack.mjs path/to/deck.md
   ```
   This writes `deck.slides` next to `deck.md` (`-o other.slides` to change it;
   `--check` validates without writing). Requires Node 20+.
4. **Fix every warning** and pack again. Warnings mean something will render wrong
   (unknown icon or group, bad grid, missing image, no alt text, a diagram label Mermaid
   can't read, a link to no slide, content or math that can't fit, a malformed question
   or attachment).
   `note:` lines report automatic figure sizing and Pro content, and need no action.
5. **Hand off.** Tell the user: open SlideKraft → sidebar → **Open Presentation** →
   choose `deck.slides`. Opening a file needs a free SlideKraft account (sign up at
   slidekraft.com if they don't have one). If the deck has questions or attachments, say
   that they need SlideKraft Pro and show as locked on a Free account. Mention anything
   they should add in the app (see "Not supported").
   Always say that the layout was checked by estimate and not seen, and suggest they flip
   through the deck once. Don't claim the slides look right.

## deck.md format

```markdown
---
title: Designing Reliable Systems
subtitle: Lessons from five years of incidents
author: Jane Smith
extra: Platform Summit 2026
notes: Welcome. Ask who has been paged this month.
color: blue
---

# Part 1: Foundations

---

# Why Reliability Matters

- Downtime erodes user trust quickly
- Incidents cost more than prevention

Note: Open with the outage story from last spring.
```

- **Frontmatter** (optional, must be first) sets the title slide and deck settings.
  The title slide is generated from it — never write a title slide yourself.
  - Title slide: `pretitle`, `title`, `subtitle`, `author`, `extra`; `notes` = title-slide speaker notes.
  - Settings: `color` (one of: red, orange, amber, yellow, lime, green, emerald, teal, cyan,
    sky, blue, indigo, violet, purple, fuchsia, pink, rose, slate, gray, neutral),
    `font` (`font-sans`, `font-serif`, `font-mono`, `font-cursive`),
    `aspect_ratio` (`16/9` default, `16/10`, `4/3`, `3/2`, `2/1`, `21/9`, `1/1`, `9/16`, `4/5`),
    `direction` (`ltr`, `rtl`), `locale` (e.g. `en-US`),
    `show_outline` (`true` lists the deck's sections on every divider; keep their titles short).
  - Backgrounds: `title_bg`, `divider_bg`, `content_bg`, `aside_bg`, `all_bg` — each a
    color, gradient, or image. See `references/backgrounds.md` for syntax and the
    readability rules (use transparency; SlideKraft has a dark theme).
- **Slides** are separated by a line containing only `---`. Never use a bare `---` line
  for anything else — not as a horizontal rule, and not inside code blocks.
- **Speaker notes:** a line starting with `Note:` — it and everything after it in that
  slide become the notes.
- **Slide type** is automatic:
  - only a single `# Heading` → section **divider** (`Note:` and an ```` ```attachments ````
    block don't count, so a heading plus attachments is still a divider)
  - contains `::: left-aside` / `::: right-aside` → content with an aside panel
  - anything else → **content**
  - put `<!-- centered -->` on a slide's first line to center its content
    (works for content and aside slides; good for quotes and key takeaways).
  - only a single ```` ```question ```` → centered automatically

## Design rules

- One idea per slide, with a `# Title` on every content slide (except question slides,
  where the question is the title).
- 40–80 words of body text; 3–5 bullets of under 12 words each. Split rather than cram —
  slides have a fixed size and overflowing content is cut off.
- Bold only key terms, not whole phrases.
- Use divider slides between sections; don't pad them with body text.
- Use the default flow (content stacked top to bottom) unless two things genuinely belong
  side by side. Then use a grid: `# [1+1] Title`. Keep to 2–3 columns.
- Prefer a diagram, image, or table over a wall of bullets when it explains better.
- Use boxes for what must stand out: one or two per slide, or up to four in a grid or as
  steps. `titled` suits definitions and comparisons, `numbered` suits sequences and
  rankings. Pick the color for its meaning and keep it consistent across the deck.
- Use reveal groups (`::: steps`) for build-up sequences, sparingly. For a process of 3–5
  stages, `::: steps waterfall`; add `arrows` only when the order matters.
- Use an `algorithm` block for language-independent pseudocode and a code block for real
  code.
- Keep Mermaid diagrams small (≈ 8 nodes or fewer) so they fit on the slide. Quote labels
  with brackets or pipes: `A["O(n) space?"]`.
- Pick `color` for where the deck will be shown. Titles, bold text, and table headers use
  it in both themes: indigo, violet, blue, purple, slate, gray, and neutral are hard to read
  on the dark theme; yellow, lime, amber, and green on the light one. sky, red, rose,
  fuchsia, and pink work on both.

## Layout numbers

Slides are laid out on a canvas 1600px wide (1600×900 at 16/9). Under a one-line title
there are about 750px of height.

| Part | Size |
|---|---|
| Column width | full 1500 · `[1+1]` 734 · `[3+2]` 887 + 581 · `[1+1+1]` 479 · beside an aside 1020 |
| Body text | 30px; a text line is 42px, a list item about 50px |
| Table row | 56px, plus 36px per extra line — at most 12 rows and the header |
| Code line | 29px — at most 24 lines |
| Algorithm line | 42px |
| Aside panel | 480px wide, 416px for text |

To match figure labels to body text, export the figure so its labels come out near 30px
at the width it is shown.

## Images

- Put image files in `images/` next to `deck.md` and reference them with a relative path:
  `![Revenue by quarter](images/revenue.png)`.
- Use only the plain `![alt](path)` form — no titles (`"…"`), no HTML `<img>`.
- Every image needs meaningful alt text.
- File names must be unique across the deck (folders are ignored when matching).
- Supported: PNG, JPG, GIF, WebP, AVIF, SVG. Keep each under ~1 MB; resize large photos.
- An image alone on its own line (blank lines around it) is a block that fills its grid
  cell; inside a paragraph it stays inline.
- Web URLs (`https://…`) also work but aren't packed — the deck then needs the network.

## Figure sizes

Block images and diagrams fill the full width of their column by default, and height
follows. A tall figure can push the text after it off the slide — slides don't scroll.

- **Figures are fitted automatically.** The pack script estimates how much room the
  slide's text needs and narrows block images and diagrams that would crowd it out,
  reporting each as a `note:` line. Notes are informational, not warnings.
- **Set a width yourself** when you know better — it always wins over fitting:
  - image: `![Architecture](images/arch.png){width=60%}`
  - diagram: put it on the fence line: ` ```mermaid {width=50%}`
  - range 10–100 (percent of the column width).
- **Diagrams are fitted too.** A diagram always stretches to its column's width, so a
  narrow top-down flowchart becomes very tall. The script estimates each diagram's shape
  from its structure (ranks and nodes of flowcharts, participants and messages of
  sequence diagrams, typical proportions for other types) and narrows it with the images.
  Prefer `graph LR` for long chains — they fit slides far better than `graph TD`.
- **For a tall figure with real text, prefer a grid:** `# [1+1] Title` with the figure
  in one column and the text in the other uses the space far better than stacking.
- **Every slide's height is checked**, including slides without figures and figures you
  sized yourself. An `aside may not fit` warning means the side panel's text is too long.
- Fitting is an estimate. Tell the user they can fine-tune any figure in SlideKraft by
  hovering it in the editor and dragging its handles.
- A `content may not fit` warning means the slide has too much: shorten or split it. Just
  over 100% may still fit, so check that slide in the app if you can't trim it.

## Questions and attachments (Pro)

Quiz/poll questions (```` ```question ```` fences with the question as JSON, one per
slide) and attachments (```` ```attachments ```` fences: videos, documents, Markdown notes)
are SlideKraft Pro features. Add them only when the user asks for a quiz, poll, check-in or
resources, and tell them once that they need SlideKraft Pro (on a Free account they show as
locked). Read `references/pro-content.md` before writing either.

## Syntax reference

Read these as needed:
- `references/syntax.md` — everything: formatting, grids, groups and box callouts, asides,
  reveal groups, anchors and in-deck links, icons, math, algorithms, Mermaid, code,
  tables.
- `references/layout-patterns.md` — ready-made slide patterns to copy.
- `references/icons.md` — the only icon names that render.
- `references/backgrounds.md` — background syntax, readability rules, SVG templates.
- `references/pro-content.md` — questions (every type) and attachments.
- `examples/sample-deck.md` — a complete example deck.

## Not supported in deck.md

- **Per-slide backgrounds, per-slide styles, templates, Google Fonts** — Pro features set
  in the app. Presentation-wide backgrounds are supported (above).

## Fallback without Node

If the pack script can't run, write `deck.md` **without frontmatter, `Note:` lines,
`<!-- centered -->`, `{width=…}` hints, questions or attachments** — those are handled by
the pack script only. The user pastes or drops it into SlideKraft's **Add multiple
slides** dialog, then uploads the `images/` folder via **Images → Upload** with **Link
matching image paths in slides** checked. Title slide, notes, theme, questions, and
attachments are then set in the app.
