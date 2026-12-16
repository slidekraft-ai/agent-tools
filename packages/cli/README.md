# @slidekraft/cli

Pack a Markdown deck and the local images it references into a `.slides`
file, ready for **Open Presentation** in [SlideKraft](https://slidekraft.com).

```bash
npx @slidekraft/cli deck.md              # writes deck.slides next to deck.md
npx @slidekraft/cli deck.md -o out.slides
npx @slidekraft/cli deck.md --check      # report warnings only
npx @slidekraft/cli --version            # also -h / --help
```

Requires Node 20+. No dependencies.

The deck syntax (layouts, asides, reveal steps, icons, math, diagrams,
backgrounds) is documented in the SlideKraft agent skill in this repository:
[`skills/slidekraft`](../../skills/slidekraft).

Licensed under Apache-2.0. See `LICENSE`, `NOTICE` and `THIRD_PARTY_NOTICES.md`.
