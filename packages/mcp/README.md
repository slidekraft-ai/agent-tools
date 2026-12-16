# @slidekraft/mcp

A local [MCP](https://modelcontextprotocol.io) server that lets an AI agent build
[SlideKraft](https://slidekraft.com) presentations: write the deck as Markdown,
validate it, and pack it with its images into a `.slides` file you open with
**Open Presentation**.

Runs locally over stdio (so it can read your image files). Node 20+, no
dependencies.

## Install

Claude Code:

```bash
claude mcp add slidekraft -- npx -y @slidekraft/mcp
```

Claude Desktop, Cursor and other clients — add to the MCP servers config:

```json
{
  "mcpServers": {
    "slidekraft": { "command": "npx", "args": ["-y", "@slidekraft/mcp"] }
  }
}
```

## Tools

| Tool | What it does |
| --- | --- |
| `list_syntax` | The authoring guide (`overview`, `syntax`, `layouts`, `backgrounds`, `icons`). Agents should read `overview` first. |
| `validate_deck` | Checks a `deck.md` (by `path`, or raw `markdown`) for mistakes that render wrongly. Writes nothing. |
| `pack_deck` | Packs `deck.md` + local images into a `.slides` file. Overwrites an existing output file. |

Use absolute paths. The server reads only the deck (`.md`/`.markdown`) and the
images it references, and writes only the `.slides` output.

Licensed under Apache-2.0. See `LICENSE`, `NOTICE` and `THIRD_PARTY_NOTICES.md`.
