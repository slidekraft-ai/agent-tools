# Questions and attachments (SlideKraft Pro)

Quiz and poll questions, and attachments (videos, documents, Markdown notes), are
**SlideKraft Pro** features. They work when a Pro account opens the deck; on a Free account
they show as locked. Add them only when the user asks for a quiz, poll, check-in, exit
ticket, or resources, and tell them once that these need SlideKraft Pro.

## Questions

A question is a ```` ```question ```` fence holding **one question as JSON**. The pack
script checks it, adds it to the deck's question bank, and rewrites the fence into the
form SlideKraft saves.

````markdown
```question mcsa 2pts
{
  "graded": true,
  "prompt": "Which planet is the largest?",
  "payload": {
    "options": { "a": "Mars", "b": "Jupiter", "c": "Venus" },
    "answer": "b",
    "explanation": "Jupiter has more than twice the mass of all other planets combined. Saturn is close in size but far lighter"
  }
}
```

Note: Give them 30 seconds before showing the answer.
````

**One question per slide, and nothing else on it.** No `#` heading: the prompt is the
heading. A slide holding only a question is centered automatically. (Live sessions use the
first question on a slide, so a second one never reaches the audience.)

- **Fence line:** `question <type>`, plus `<n>pts` for graded questions (default 1 point).
  Types: `mcsa` (one answer), `mcma` (several answers), `tf`, `text`, `numeric`, `rank`,
  `match`, `gridsa` (grid, one choice per row), `scale`, `dot` (spread points).
- **JSON:** exactly `graded`, `prompt` and `payload`. Every type-specific field (`options`,
  `answer`, `explanation`, `dots`, `min`, `max`, `labels`, `rows`, `columns`, …) goes
  **inside** `payload`.
- **Quiz or poll:** `"graded": true` is a quiz question with a correct `answer`;
  `"graded": false` is a poll with no answer. `scale` and `dot` are always polls and
  `numeric` is always graded (`graded` may be omitted for those three). No points on polls.
- **Option keys** are yours to choose (`a`, `opt1`, …); `answer` refers to them. SlideKraft
  replaces them with its own ids.
- **Explanations** (quiz only) say why the answer is right and why the likeliest wrong
  choice is wrong. They show after answering.
- **Markdown and math** work in prompts and options: `$x^2$`, `**bold**`, code fences in
  the prompt. It's JSON, so escape newlines (`\n`) and double every LaTeX backslash
  (`"$\\frac{a}{b}$"`). A single backslash isn't always a JSON error: `\frac`, `\text`,
  `\times`, `\beta` and `\rightarrow` parse but come out broken, and the pack script
  rejects them. Images don't work in questions.
- **`text` answers** are compared ignoring case, extra spaces, and punctuation at either
  end. **`match`** may have more right-hand options than left ones, as distractors.
- The correct answers are stored in the `.slides` file. SlideKraft keeps them from the
  audience during live sessions, but anyone given the file itself can read them.

### Question types

Each block is the fence body for its type; the fence line is shown above it.

`question mcma 2pts`
```json
{
  "graded": true,
  "prompt": "Which of these are prime numbers? Select all that apply.",
  "payload": {
    "options": { "a": "2", "b": "9", "c": "4", "d": "5" },
    "answer": ["a", "d"],
    "explanation": "2 and 5 are prime. 9 is tempting because it is odd, but 9 = 3 × 3"
  }
}
```

`question tf`
```json
{
  "graded": true,
  "prompt": "Sound travels faster in water than in air.",
  "payload": {
    "answer": "true",
    "explanation": "About 1480 m/s in water against 343 m/s in air: particles are closer together"
  }
}
```

`question text`
```json
{
  "graded": true,
  "prompt": "What is the capital of France? (one word)",
  "payload": { "answer": "Paris", "explanation": "Paris. Lyon is large but not the capital" }
}
```

`question numeric 2pts`
```json
{
  "prompt": "What is the value of $\\pi$, to 2 decimal places?",
  "payload": { "answer": 3.14, "tolerance": 0.005, "explanation": "$\\pi \\approx 3.14159$" }
}
```

`question rank 3pts`
```json
{
  "graded": true,
  "prompt": "Rank these planets by distance from the Sun, closest first:",
  "payload": {
    "options": { "a": "Mercury", "b": "Venus", "c": "Earth", "d": "Mars" },
    "answer": ["a", "b", "c", "d"],
    "explanation": "Mercury, Venus, Earth, Mars. Venus is often misplaced because it is the brightest"
  }
}
```

`question match 3pts`
```json
{
  "graded": true,
  "prompt": "Match each country to its capital:",
  "payload": {
    "leftOptions": { "l1": "France", "l2": "Japan", "l3": "Brazil" },
    "rightOptions": { "r1": "Tokyo", "r2": "Paris", "r3": "Brasília" },
    "answer": { "l1": "r2", "l2": "r1", "l3": "r3" },
    "explanation": "Rio de Janeiro was Brazil's capital until 1960"
  }
}
```

`question gridsa 3pts`
```json
{
  "graded": true,
  "prompt": "For each organelle, select its primary function:",
  "payload": {
    "rows": { "r1": "Mitochondria", "r2": "Nucleus", "r3": "Ribosome" },
    "columns": { "c1": "Protein synthesis", "c2": "Energy production", "c3": "Genetic control" },
    "answer": { "r1": "c2", "r2": "c3", "r3": "c1" },
    "explanation": "The nucleus is tempting for protein synthesis because it holds the DNA"
  }
}
```

`question scale` (poll; at most 10 values)
```json
{
  "prompt": "How confident are you with this topic right now?",
  "payload": { "min": 1, "max": 5, "labels": { "1": "Not at all", "5": "Very confident" } }
}
```

`question dot` (poll; 4–8 options)
```json
{
  "prompt": "Spread 10 points across the topics you most want next week:",
  "payload": {
    "options": { "a": "Performance", "b": "Security", "c": "Testing", "d": "Cost" },
    "dots": 10
  }
}
```

`question mcsa` (poll: no `answer`)
```json
{
  "graded": false,
  "prompt": "Which best describes your team today?",
  "payload": {
    "options": { "a": "One codebase", "b": "A few services", "c": "Many small services" }
  }
}
```

## Attachments

Attachments open from a slide's attachment list in SlideKraft; they never take room on the
slide. Put an ```` ```attachments ```` fence at the end of the slide (before any `Note:`)
holding a JSON array:

````markdown
# [1+1] Newton's second law

$$F = ma$$

- Force is mass times acceleration

```attachments
[
  { "type": "video", "title": "Lecture video",
    "url": "https://www.youtube.com/watch?v=abc123", "category": "Required" },
  { "type": "document", "title": "Lab handout", "url": "https://example.edu/lab3.pdf" },
  { "type": "markdown", "title": "Worked solution",
    "file": "attachments/solution.md", "category": "Supplemental" }
]
```

Note: The solution is in the attachments.
````

| Field | Notes |
| --- | --- |
| `type` | `video`, `document` or `markdown`. Required. |
| `title` | Required. |
| `url` | `video` and `document`. Videos: YouTube, Vimeo, Kaltura, `.mp4`, `.webm`. Documents: any http(s) link (PDF, Google Docs/Sheets/Slides, …). |
| `file` | `markdown`: a `.md` file, path relative to `deck.md`. Preferred over `md`. |
| `md` | `markdown`: the body inline, as a JSON string. Only for a line or two. |
| `category` | Optional grouping: `Required`, `Resources`, `Supplemental`, or your own. |
| `scope` | `slide` (default) or `section`. See below. |

- **Markdown attachments** take the same Markdown as slides: headings, lists, code, math,
  Mermaid, and images (`![alt](fig.png)`, relative to the attachment file), which are packed
  with the deck. No questions inside them. At most 50,000 characters.
- The same `url` or `file` on several slides becomes one attachment shown on each, with
  the first title and category.

**Placement.** By default an attachment shows only on the slide it's on, on every kind of
slide. `"scope": "section"` widens it. For resources that cover a whole section, put them
on the section's divider with `"scope": "section"`; for the whole deck (a syllabus), put
them in the title-slide file with `"scope": "section"`.

| Slide | `"scope": "section"` shows it on |
| --- | --- |
| Divider | every slide until the next divider |
| Title slide | every slide in the deck |
| Content | (no effect; warns) |

The title slide comes from the frontmatter, so its attachments live in a JSON file of the
same array format, named in the frontmatter. Its path, and any `file` paths inside it, are
relative to `deck.md`; keep it next to `deck.md`:

````markdown
---
title: Physics 101
attachments: title-attachments.json
---

# Part 1: Motion
````

For a course-wide syllabus, put it in that file with `"scope": "section"`.
