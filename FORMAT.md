# The `.slides` file format

A `.slides` file is a SlideKraft presentation as a single JSON document. You open
one with **Open Presentation** in [SlideKraft](https://slidekraft.com), and the
app's **Save** produces the same format. Everything a deck needs is inside:
slides, speaker notes, settings, and images (inline).

Most people should not write this format by hand. The [skill](skills/slidekraft),
[CLI](packages/cli) and [MCP server](packages/mcp) in this repository build
`.slides` files from a Markdown deck and are kept in step with the format. This
document is for anyone who reads or writes the format directly.

**Current format version: 1**

## Envelope

```json
{
  "app": "SlideKraft - Powerful Markdown Presentations",
  "version": 1,
  "since": "2026-10-31T20:04:26.188Z",
  "generator": "slidekraft-cli/0.1.0",
  "data": { }
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `version` | integer | The **format version** (this document). Writers set it to the highest version they implement. |
| `app` | string | Product name of the writer. Informational. |
| `since` | string (ISO 8601) | When the file was written. Informational. |
| `generator` | string, optional | The tool and version that wrote the file, as `name/version`: `slidekraft-cli`, `slidekraft-mcp` or `slidekraft-skill`. Informational. The app's own Save omits it; other writers may set their own name. |
| `data` | object | The deck. See [Deck](#deck-data). |

Readers must use `data` and nothing else to decide how to open a file; `app`,
`since` and `generator` carry no meaning. (SlideKraft counts which tools write the
files it opens, as anonymous totals.) Note that `data` also has its own `version` field
(a string such as `"1.0.0"`). That is unrelated deck metadata, **not** the format
version; do not use it for compatibility decisions.

## Versioning rules

`version` is a single integer, the *major* version of the format. There is no minor
version, because every non-breaking change is handled by the compatibility rules
below.

**These changes do not bump the version:**

- Adding a new optional field to `data`, to a slide, or to an image.
- Adding new Markdown syntax or new values for an existing setting (a new aspect
  ratio, font or theme).
- Anything an older reader can safely ignore.

**Only a breaking change bumps it** — one an older reader would misread rather
than ignore, such as renaming or removing a field that readers rely on, or
changing what a field means. When that happens, the new version number, what
changed, and how to migrate are recorded in [History](#history), and the tools in
this repository start writing the new version in the same release.

### Guarantees

1. **Backward compatibility.** A file written at any earlier version opens in
   every later SlideKraft release. A format change never strands an old file; the
   app's loader keeps accepting every shape listed in [History](#history).
2. **Additive changes are safe.** Unknown fields are preserved, not rejected. A file
   that uses newer optional features still opens in an older app; features that app
   doesn't know are ignored or shown in their raw form.
3. **Writers state their version.** A writer sets `version` to the highest format
   version it implements, and does not use features from a later one.

### What readers should do

SlideKraft's loader reads `data`, fills in anything missing with defaults, and does
not currently inspect `version`. If you write your own reader:

- Treat a `version` **higher** than you implement as best-effort: read what you
  understand, ignore the rest, and tell the user the file came from a newer format.
- Treat a missing or lower `version` as the earliest format described here.
- Never refuse a file solely because of an unknown field.

## Deck (`data`)

Version 1 files written by this repository's tools contain these fields. A reader
should fill in a default for anything absent (SlideKraft's loader does).

| Field | Type | Notes |
| --- | --- | --- |
| `slides` | array of `[id, slide]` pairs | **Required.** Ordered. The first entry is the title slide. |
| `frontmatter` | object | Title-slide fields: `pretitle`, `title`, `subtitle`, `author`, `extra`. |
| `images` | object | Image pool, keyed by image id. See [Images](#images). |
| `questions` | object | Optional. Question bank, keyed by question id. See [Questions](#questions). |
| `attachments` | object | Optional. Attachments, keyed by attachment id. See [Attachments](#attachments). |
| `type` | string | `"slides"` for a presentation. (`"tslides"` is a template, not opened by Open Presentation.) |
| `theme`, `color`, `font` | string / object | Visual settings; `color` is `{ base, text: { light, dark } }`. An unknown `color`, `font`, `aspect_ratio` or `direction` falls back to its default. |
| `aspect_ratio` | string | For example `"16/9"`. |
| `direction` | `"ltr"` \| `"rtl"` | Text direction. |
| `locale` | string | BCP 47 tag such as `"en-US"`. |
| `bg` | object | Presentation-wide backgrounds, keyed by area: `all`, `title`, `divider`, `content`, `content > aside`. Each value is an array of color, gradient or image entries. |
| `slide_styles` | object | Optional. Per-slide-type style overrides, e.g. `{ "divider": { "show_outline": true } }`. |
| `id` | string | Deck id. The app assigns a fresh one when it opens the file as a new presentation. |
| `parent_id` | string | Optional. The `id` of the deck this one was copied from (its immediate parent only), set by the app when it makes a copy. Informational: kept for audit, never used for access. Tools that write new decks leave it out. |
| `created_at`, `last_updated_at` | string (ISO 8601) | Informational. |
| `version` | string | Unrelated to the format version; see [Envelope](#envelope). |

The app also stores other fields in files it saves itself (per-slide config and so on).
They are optional and additive.

**Not part of the format:** `sessions` (live-session data) is never written to a
file, and `slideshow_settings` is per-show state. Do not write either.

**Retired:** `creator_hash`, found in files the app saved before December 2026, is
ignored and dropped when the file opens. Ownership is decided by the SlideKraft
server, never by anything in a file. Do not write it.

### Slides

Each entry of `slides` is `[id, slide]`:

```json
["01M69S0FECFVE1H2GVFK7AM4SH", { "md": "# Part 1", "notes": "", "hidden": false, "type": "divider" }]
```

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | Unique within the deck. SlideKraft uses ULIDs. |
| `md` | string \| `false` | The slide's Markdown. `false` for the title slide, which is rendered from `frontmatter`. |
| `notes` | string | Speaker notes (Markdown). |
| `hidden` | boolean | A hidden slide stays in the deck but is not shown in the presentation. |
| `type` | string | `title`, `divider`, `content`, `content-centered`, `content-with-left-aside`, `centered-content-with-left-aside`, `content-with-right-aside` or `centered-content-with-right-aside`. Derived from `md` when absent (the centered variants are never derived). |
| `attribs` | object | Optional. Figure sizes keyed `image-<image id>` / `mermaid-<hash>` → `{ width_percent }` (10–100). |
| `attachments` | array of strings | Optional. Ids of the [attachments](#attachments) shown on this slide. |
| `section_attachments` | array of strings | Optional, title and divider slides only. Attachments shown on every slide of the section: from a divider until the next divider, from the title slide on every slide. |

### Images

Images are stored inline. A slide references one as `![alt](app://<image id>)`, and
`images[<image id>]` holds the data:

| Field | Type | Notes |
| --- | --- | --- |
| `src` | string | A `data:` URL (base64, or percent-encoded text for SVG). |
| `fn` | string | Original file name. |
| `alt` | string | Alt text. |
| `width`, `height` | number | Pixel size. |
| `bg` | boolean | `true` if the image is used as a background rather than in a slide. |

### Questions

Quiz and poll questions (a SlideKraft Pro feature). A slide asks one with a fenced block
whose info string is `question <type>`, plus `<n>pts` for graded questions, and whose only
line is the question id:

````
```question mcsa 2pts
q_k3v9x0ab
```
````

`questions[<id>]` holds the question:

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | Same as its key: `q_` followed by letters and digits. |
| `type` | string | `mcsa`, `mcma`, `tf`, `text`, `numeric`, `rank`, `match`, `gridsa`, `scale` or `dot`. |
| `graded` | boolean | `true` for a quiz question with a correct answer, `false` for a poll. |
| `prompt` | string | Markdown. |
| `payload` | object | Type-specific: `options`, `answer`, `explanation`, `tolerance`, `leftOptions`/`rightOptions`, `rows`/`columns`, `min`/`max`/`labels`, `dots`, `shuffle`. |

A question block whose id is not in `questions` is dropped when the file opens. Correct
answers (`payload.answer`, `payload.explanation`) are part of the file: anyone given the
file can read them.

### Attachments

Material that opens from a slide's attachment list (a SlideKraft Pro feature).
`attachments[<id>]` holds:

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | Same as its key. SlideKraft uses `vid_`, `doc_` or `md_` and 8 letters and digits. |
| `type` | string | `video`, `document` or `markdown`. |
| `title` | string | |
| `url` | string | `video` and `document`: an http(s) URL. |
| `md` | string | `markdown`: the body, at most 50,000 characters. May reference pool images as `app://<image id>`. |
| `platform` | string | How it opens: `youtube`, `vimeo`, `kaltura`, `direct` (video file), `pdf`, `word`, `excel`, `powerpoint`, `google-docs`, `google-sheets`, `google-slides`, `google-drive`, `markdown`, or `url`. |
| `category` | string | Optional grouping, such as `Required`, `Resources` or `Supplemental`. |

Slides refer to attachments by id from `attachments` and `section_attachments`
([Slides](#slides)). Ids with no entry are dropped when the file opens.

## History

| Version | Status | Notes |
| --- | --- | --- |
| 1 | current | The format described above. The loader also accepts earlier shapes that predate this document: `slides` as an array of slide objects (ids assigned on load), a single `md` string with a separate `notes` string, decks with missing settings (defaults applied), and older `bg` area keys: `content > left-aside`/`content > right-aside` and `divider + content` are migrated on load; `content > header`, `content > body`, `content > footer` and `divider > footer` are dropped. Later additions that didn't change the version: the optional envelope field `generator`; the optional deck field `parent_id`; `creator_hash` retired (ignored and dropped on open); `questions`, `attachments` and the slide fields `attachments`/`section_attachments` documented (the app has always written them). |

## Changing the format

When the format changes, update this document and the version together: add the
change to [History](#history), and if it is breaking, bump `version`. The tools in
this repository write exactly the version stated at the top of this file; their
tests fail if the two disagree.
