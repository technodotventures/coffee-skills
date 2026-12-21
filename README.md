# Coffee for Claude Code and MCP clients

Use [Coffee](https://meetcoffee.ai) to turn meeting decisions into tasks, find client work, and draft updates for review. Coffee checks workspace membership and permissions on every call.

## Connect Claude Code

From your project, add the full developer connection.

```sh
claude mcp add --transport http coffee https://meetcoffee.ai/api/mcp
```

For an Australian workspace, use `https://sydney.meetcoffee.ai/api/mcp`. Open `/mcp` in Claude Code, select Coffee and sign in in your browser. Start with read access for the work you need.

## Install the Coffee skill

Copy [SKILL.md](skills/coffee/SKILL.md) to `~/.claude/skills/coffee/SKILL.md` for personal use or `.claude/skills/coffee/SKILL.md` in your project. From a clone of this repository, the following installs it for your account and preserves any existing file.

```sh
mkdir -p ~/.claude/skills/coffee
cp -n skills/coffee/SKILL.md ~/.claude/skills/coffee/SKILL.md
```

Start a new session, then try `/coffee Show my unfinished tasks for this week. Group them by project and include links.`

## Other clients

| Client | URL | First tool |
| --- | --- | --- |
| ChatGPT or Claude connector | `https://meetcoffee.ai/api/mcp/app` | `list_workspaces` |
| Claude Code, Codex, Cursor or your own client | `https://meetcoffee.ai/api/mcp` | `ListMyWorkspaces` |

Each endpoint needs its own OAuth grant. The connector offers 25 tools, including reports, proposal drafts and portal apps. The full gateway exposes the developer catalog. Your grant determines which tools appear.

See [agents.md](agents.md) for permission names, OAuth steps, worked examples and error handling. [Coffee documentation](https://docs.meetcoffee.ai) covers the rest of the workspace.
