# SlideKraft slide syntax

Slides are Markdown (CommonMark + tables, typographer, auto-linking) with a few
extensions. Everything here works in `deck.md`; each slide is the text between `---` lines.

## Basics

```markdown
# Slide Title

A short paragraph introducing the idea.

- Short, clear bullet
- Second supporting point

1. Numbered step
2. Next step

**bold**, *italic*, ~~strike~~, `inline code`, [a link](https://example.com)

> A blockquote
```

Inline HTML works for what Markdown lacks — use sparingly:
`First line<br>Second line`, `<mark>highlight</mark>`, `H<sub>2</sub>O`, `E = mc<sup>2</sup>`,
`<span style="color: green;">green</span>`.

## Slide types

| Type | How you get it |
|---|---|
| Title | Generated from frontmatter — never write it |
| Divider | The slide is only one `# Heading` line |
| Content | Default |
| Centered content | `<!-- centered -->` as the slide's first line |
| Content + left/right aside | A `::: left-aside` or `::: right-aside` block in the slide |
| Centered content + aside | Both of the above |

## Grid layouts

Put a bracketed expression between `#` and the title. Rows are separated by `/`; numbers
joined by `+` are column spans. **Every row must add up to the same total.**

```markdown
# [1+1] Before and After

**Before**: nightly batch jobs, 4-hour delay.

**After**: streaming pipeline, 11-minute delay.
```

Each block element — paragraph, list, table, code block, heading, image on its own line —
fills the next cell, left to right, top to bottom. Extra elements beyond the expression
flow into an implicit row of single-column cells (usually a mistake: a stray blank line
splitting a paragraph, or a heading that should be grouped with its list). For a full-width
row below columns, add it to the grid: `[3+2/5]`.

| Expression | Layout | Use for |
|---|---|---|
| `[1+1]` | two equal columns | comparisons, text + image |
| `[2+1]` / `[1+2]` | wide + narrow | main content + side note |
| `[1+1+1]` | three equal columns | options, categories |
| `[3/1+2]` | full-width row, then two columns | intro sentence + details |
| `[2+1/3]` | two columns, then full-width row | content + summary |
| `[2+2/1+3]` | four-column grid, two rows | complex mixed layouts |

Keep to 2–3 columns. A grid expression also works on aside slides (it applies to the main area).

## Groups

Wrap several blocks in `:::` fences to make them share one grid cell:

```markdown
# [2+1] Grouped

:::
## Main idea

- Point one
- Point two
:::

A side note fills the right column.
```

Add a class after the opening `:::` to style the group:

| Class | Effect |
|---|---|
| *(none)* | plain group |
| `centered` | center-aligned text |
| `no-bullets` | lists without bullet markers |
| `highlighted` | yellow highlight background |
| `hidden` | in the Markdown but not shown |
| `box` | bordered box in the theme color |
| `box-info` | blue callout |
| `box-success` | green callout |
| `box-warning` | amber callout |
| `box-error` | red callout |
| `box-important` | violet callout |

```markdown
:::box-warning
**Heads up:** this API is deprecated in v3.
:::
```

Boxes take modifiers after the class, alone or combined:

| Modifier | Effect |
|---|---|
| `titled` | the first element (a `###` heading, or an algorithm's `\caption`) becomes a title band |
| `icon` | shows the box's icon |
| `numbered` | numbers the box 1, 2, 3… among the slide's `numbered` boxes, starting at 1 inside each `:::` group; with `accent`, on a colored strip |
| `accent` | thicker edge on the starting side |

```markdown
::: box-warning titled icon
### Common mistake

Off-by-one errors in the loop bound.
:::
```

To nest groups, give the outer one more colons; each closes with as many as it opened:

````markdown
# Nested

:::: box
**Key idea**

::: highlighted
This part stands out.
:::

Back in the box.
::::
````

The same goes for a group inside an aside: `:::: right-aside` … `::::`. Asides themselves
always go at the top level. With equal fences the first `:::` closes the outer group.
These are the only valid classes — anything else is flagged by the pack script.

## Asides

A side panel next to the main content. Put the aside block after the main content:

```markdown
# Performance Benchmarks

Response time dropped from 340 ms to 28 ms after switching to edge caching.

::: right-aside
**Test environment**

- 3 regions
- 90-day average
:::
```

Use `::: left-aside` for the left side. Keep asides short: a definition, context, a source.

## Reveal groups

Control how content appears while presenting:

| Class | Behavior |
|---|---|
| `steps` | children appear one per step and stay |
| `steps waterfall` | like `steps`, each step indented further than the last (3–5 steps fit best; no extra indent after the 6th) |
| `steps waterfall arrows` | like `steps waterfall`, with an arrow from each step to the next; `arrows` needs `waterfall` |
| `steps-horizontal` | like `steps`, laid out side by side in equal columns |
| `together` | everything inside appears as one step |
| `one-at-a-time` | each step replaces the previous child (same space); print shows them stacked |

```markdown
# Rollout Plan

::: steps
**Phase 1** — internal pilot

**Phase 2** — beta customers

**Phase 3** — general availability
:::
```

Each direct child is one step; a list directly inside contributes its items as steps.
Print and handout views show everything.

## Anchors and in-deck links

Name a slide by ending its title line with `{#name}` (letters first; then letters, digits,
`-`, `_`). Link to it from any slide with `[text](#name)`:

```markdown
# Appendix: Full Benchmark Data {#benchmarks}
```

```markdown
Details in [the benchmark appendix](#benchmarks).
```

## Images

```markdown
![Revenue by quarter](images/revenue.png)
```

Alone on its own line = block image filling its grid cell. Set its width (10–100% of the
column) with a hint right after the closing parenthesis — the pack script turns it into
the size the editor's resize handles use, and fits unsized images automatically:

```markdown
![Revenue by quarter](images/revenue.png){width=60%}
```

Group an image with a caption:

```markdown
# [1+1] Image With Caption

:::
![Architecture diagram](images/architecture.png)

*Figure 1: current architecture*
:::

Text in the right column.
```

## Icons

`:icon[Name]:` renders an inline icon that inherits text color and size. Only names in
`icons.md` render.

```markdown
# :icon[Rocket]: Launch Milestone

- :icon[CheckSquare]: Task completed
- :icon[Square]: Task pending

Ingest :icon[ArrowRight]: Transform :icon[ArrowRight]: Serve
```

## Math (KaTeX)

Inline `$…$` or `\(…\)`; display `$$…$$` or `\[…\]`:

```markdown
The roots of $ax^2 + bx + c = 0$ are:

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$
```

Display math doesn't wrap or shrink: wider than its column, it runs over the next one. In a
half-width column keep a line to about 35 rendered characters. Break longer formulas with
`\begin{aligned} … \\ … \end{aligned}`, or give them a full-width row: `[1+1/2]`.

## Algorithms

Write pseudocode in an `algorithm` fence with LaTeX `algorithmic` or `algpseudocode`
commands (not `algorithm2e`):

````markdown
```algorithm
\caption{Euclid's algorithm}
\Require $a, b \in \mathbb{N}$
\While{$b \neq 0$}
  \State $(a, b) \gets (b, a \bmod b)$ \Comment{swap}
\EndWhile
\State \Return $a$
```
````

- `\begin{algorithm}` and `\begin{algorithmic}` are optional; leave them out.
- Commands: `\State`, `\Statex`, `\If`/`\ElsIf`/`\Else`/`\EndIf`, `\For`/`\ForAll`/`\EndFor`,
  `\While`/`\EndWhile`, `\Repeat`/`\Until`, `\Loop`/`\EndLoop`,
  `\Function{name}{args}`/`\EndFunction`, `\Procedure{name}{args}`/`\EndProcedure`,
  `\Call{name}{args}`, `\Return`, `\Print`, `\Break`, `\Continue`, `\Require`, `\Ensure`,
  `\Input`, `\Output`, `\Comment`, `\caption`. Every block needs its `\End…`.
- Inside a line or condition: `\And`, `\Or`, `\Not`, `\True`, `\False`, `\To`, `\DownTo`,
  `\textbf{…}`, `\textit{…}`. Put math in `$…$`; other LaTeX (`\quad`, `\newcommand`, …)
  doesn't work outside it.
- Captions may contain math and are shown after "Algorithm:". Putting the signature there,
  as in `\caption{Merge$(A, lo, hi)$}`, saves the `\Procedure` and `\EndProcedure` lines.
- Captions aren't numbered. Number the lines with ` ```algorithm numbered `.
- The whole algorithm is one reveal step. Keep it under ~12 lines, counting `\End…` lines.
- Anything that doesn't parse shows as a plain code block.

## Mermaid diagrams

````markdown
```mermaid
graph LR
    A[Request] --> B{Cached?}
    B -->|Yes| C[Return]
    B -->|No| D[Fetch]
```
````

Flowcharts, sequence, pie, mindmap, timeline, and other Mermaid types work. **Quote
flowchart labels that contain `( ) [ ] { } |`**, or the slide shows an error instead of the
diagram: `A["Use O(1) space?"]`, `A -->|"f(x)"| B`. Keep diagrams small. Set a diagram's width on its fence line:

````markdown
```mermaid {width=50%}
graph TD
    A[Plan] --> B[Build] --> C[Ship]
```
````

Without a hint, the pack script estimates the diagram's shape and narrows it when it
would push other content off the slide; the user can fine-tune it with the resize
handles in the app. Long chains read better as `graph LR` than `graph TD`.

## Code and tables

````markdown
```python
def greet(name):
    return f"Hello, {name}!"
```
````

Code blocks are syntax-highlighted when the language is named. Keep them under ~12 lines.
Leave a blank line after a table, or the next paragraph becomes a table row.

```markdown
| Feature | Basic | Pro |
|---------|:-----:|:---:|
| Export  | Yes   | Yes |
| Cloud   | No    | Yes |
```

## Video

A fenced `video` block with a YouTube, Vimeo, Kaltura (embed URL), or direct MP4/WebM URL
embeds a player. It fills its column at 16:9, so put it in a grid column — at full width
it is taller than the slide under a title:

````markdown
```video
https://www.youtube.com/watch?v=dQw4w9WgXcQ
```
````
