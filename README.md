# Coffee for Claude Code and MCP clients

Find tasks, summarize meetings and prepare client drafts in
[Coffee](https://meetcoffee.ai). Start with the connection for your client.

| Client | Setup |
| --- | --- |
| Claude Code, Codex or Cursor | [Connect the full gateway](agents.md#claude-code-codex-and-cursor) |
| ChatGPT or Claude | [Add the directory connector](agents.md#chatgpt-and-claude-connectors) |
| Custom client | [Discover the OAuth endpoints](agents.md#custom-clients) |

## Install `/coffee` in Claude Code

[Connect Coffee](agents.md#claude-code-codex-and-cursor) in the project
where you plan to use it. The [skill](skills/coffee/SKILL.md) adds the
command. It grants no access on its own.

Run this from the root of this checkout for a personal install. For one
project, set `dest` to `/path/to/project/.claude/skills/coffee` instead.

```sh
dest="${CLAUDE_CONFIG_DIR:-${HOME:?}/.claude}/skills/coffee"
if [ -e "$dest/SKILL.md" ] || [ -L "$dest/SKILL.md" ]; then
  printf 'Kept existing %s/SKILL.md\n' "$dest"
else
  mkdir -p "$dest" && (set -C; cat < skills/coffee/SKILL.md > "$dest/SKILL.md")
fi
```

If a skill already exists, compare it with the [current file](skills/coffee/SKILL.md)
before replacing it.

## Check the connection

In your project, check that `/skills` lists `coffee` and `/mcp` shows Coffee
as connected. Try this with workspace read access.

```text
/coffee Show my unfinished tasks. Group them by project and include links.
```

Check the workspace and assignee. A task can appear on several boards
and still count once. See the [worked examples](agents.md#worked-examples)
for board changes, meeting notes, client drafts and agent assignments.
