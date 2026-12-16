# SlideKraft for AI agents

Let an AI agent build a complete [SlideKraft](https://slidekraft.com) presentation:
it writes the presentation as Markdown (layouts, boxes, asides, reveal steps, icons, math,
algorithms, diagrams, backgrounds, local images), validates it, and packs everything into
a `.slides` file that you open with **Open Presentation** in SlideKraft. With
SlideKraft Pro, presentations can also carry quiz and poll questions and attachments
(videos, documents, Markdown notes).

Opening a `.slides` file in SlideKraft needs a free account. If the presentation has questions or
attachments, they work with SlideKraft Pro; on a Free account they show as locked until
you upgrade.

This repository contains three pieces that release together:

| Piece | What it is | Where |
| --- | --- | --- |
| **Skill** | The authoring guide the agent reads, plus the pack script, for any agent that reads Agent Skills | [`skills/slidekraft`](skills/slidekraft) |
| **CLI** | Packs a presentation from the shell (`npx -y @slidekraft/cli deck.md`, `--check` to validate only): `@slidekraft/cli` | [`packages/cli`](packages/cli) |
| **MCP server** | `validate_deck`, `pack_deck`, `list_syntax` for any MCP client: `@slidekraft/mcp` | [`packages/mcp`](packages/mcp) |

## Install

Every agent takes the same two pieces. The **skill** is the `skills/slidekraft` folder, also
released as `slidekraft-skill.zip` (one folder, `slidekraft`) on the
[latest release](https://github.com/slidekraft-ai/agent-tools/releases/latest). The **MCP
server** runs with `npx -y @slidekraft/mcp`. Only where they go differs. Requires Node 20+.

### Antigravity

Add the server to `~/.gemini/config/mcp_config.json` (or `.agents/mcp_config.json` in a
workspace), which the Antigravity app, IDE, and CLI share:

```json
{
  "mcpServers": {
    "slidekraft": { "command": "npx", "args": ["-y", "@slidekraft/mcp"] }
  }
}
```

For the skill, put the `slidekraft` folder in Antigravity's skills folder. See Google's
[MCP docs](https://antigravity.google/docs/mcp).

### Claude

Claude Code installs the skill and the MCP server in one step:

```bash
claude plugin marketplace add slidekraft-ai/agent-tools
claude plugin install slidekraft@slidekraft
```

Or, inside a session: `/plugin marketplace add slidekraft-ai/agent-tools`, then
`/plugin install slidekraft@slidekraft`.

In Claude.ai and Claude Desktop, upload `slidekraft-skill.zip` as a skill. The skill packs
presentations with the script it bundles, so it needs code execution.

### Codex

Add the MCP server to `~/.codex/config.toml`, which the Codex CLI and IDE extension share,
or run `codex mcp add slidekraft -- npx -y @slidekraft/mcp`:

```toml
[mcp_servers.slidekraft]
command = "npx"
args = ["-y", "@slidekraft/mcp"]
```

For the skill, put the `slidekraft` folder in `~/.agents/skills/` (or `.agents/skills/` in a
repository):

```bash
mkdir -p ~/.agents/skills && unzip slidekraft-skill.zip -d ~/.agents/skills/
```

See OpenAI's [MCP](https://developers.openai.com/codex/mcp) and
[skills](https://developers.openai.com/codex/skills) docs for the paths your version reads.

### OpenCode

Add the server to `opencode.json` (or `opencode.jsonc`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "slidekraft": { "type": "local", "command": ["npx", "-y", "@slidekraft/mcp"] }
    }
  }
}
```

Or run `opencode mcp add slidekraft -- npx -y @slidekraft/mcp` (project config; add
`--global` for your global one). For the skill, put the `slidekraft` folder in
`~/.config/opencode/skills/` (or `.opencode/skills/` in a project). See OpenCode's
[MCP](https://opencode.ai/docs/mcp-servers) and [skills](https://opencode.ai/docs/skills) docs.

### Other agents and MCP clients (Cursor, …)

Most clients take an MCP server in this form; check your client's docs for where it goes:

```json
{
  "mcpServers": {
    "slidekraft": { "command": "npx", "args": ["-y", "@slidekraft/mcp"] }
  }
}
```

If your agent reads Agent Skills, put the `slidekraft` folder in its skills folder too.
Codex and OpenCode both also read `~/.agents/skills/`.

### Command line

```bash
npx -y @slidekraft/cli deck.md          # writes deck.slides next to deck.md
npx -y @slidekraft/cli deck.md --check  # checks the presentation without writing a file
```

The tool never contacts any service: image files are read locally and written into the
`.slides` file.

### Check that it's working

Restart your agent after setting it up, then ask it "Which SlideKraft tools do you have?"
It should mention the SlideKraft skill or the `pack_deck` tool.

## The `.slides` format

The file format is versioned and documented in [`FORMAT.md`](FORMAT.md): the
envelope, what the version number promises, and the compatibility guarantees.

## Privacy

The CLI, the MCP server, and the skill work entirely offline: they never contact
SlideKraft or any other service. Each `.slides` file they write names the tool and
version in its `generator` field (for example `slidekraft-cli/0.1.0`). When you
open the file, SlideKraft counts which tool made it as an anonymous total; nothing
about you or your presentation is sent.

## About this repository

This is a release mirror. The skill, CLI and MCP server are built from
SlideKraft's own source (which is not public) and published here as one
squashed commit per release, so the history is releases, not development.
Issues are welcome; we are not accepting pull requests at the moment.

## Licence

Apache-2.0. See [`LICENSE`](LICENSE), [`NOTICE`](NOTICE) and
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). The SlideKraft application
itself is proprietary; only the code in this repository is licensed here.
