# Coffee for MCP clients

Find tasks, summarize meetings and prepare client drafts in
[Coffee](https://meetcoffee.ai). **Already connected?** Start with the
[workspace check](agents.md#choose-the-workspace) or jump to the
[worked examples](agents.md#worked-examples).

## Connect Coffee

| Client | Setup |
| --- | --- |
| Claude Code, Codex CLI or Cursor | [Full gateway and regional URLs](agents.md#claude-code-codex-and-cursor) |
| ChatGPT or Claude | [Directory connector](agents.md#chatgpt-and-claude-connectors) |
| Custom MCP client | [OAuth discovery and tool listing](agents.md#custom-clients) |

For a first task lookup, request only `coffeeConnect.workspace.read`.
Review the [permissions](agents.md#permissions) before signing in.
One connection can reach multiple workspaces.

## Install the Coffee skill

The optional [skill](skills/coffee/SKILL.md) adds `/coffee` in Claude Code
or `$coffee` in Codex. It grants no access. Run the block below from this
checkout's root for a personal Claude Code install. For another destination,
replace the `dest` line and substitute your project path where applicable.

| Install for | Replacement line |
| --- | --- |
| [Codex, personal](https://developers.openai.com/codex/skills/) | `dest="${HOME:?}/.agents/skills/coffee"` |
| Claude Code, one project | `dest="/path/to/project/.claude/skills/coffee"` |
| Codex, one project | `dest="/path/to/project/.agents/skills/coffee"` |

```sh
(
  dest="${CLAUDE_CONFIG_DIR:-${HOME:?}/.claude}/skills/coffee"
  if [ -e "$dest/SKILL.md" ] || [ -L "$dest/SKILL.md" ]; then
    printf 'Kept existing %s/SKILL.md\n' "$dest"
  else
    set -C
    mkdir -p "$dest" && cat > "$dest/SKILL.md"
  fi
) < skills/coffee/SKILL.md
```

The installer keeps existing files. Compare your copy with the
[current skill](skills/coffee/SKILL.md) before replacing it.

## Check the connection

In Claude Code, check Coffee in `/mcp` in the target project. If `/skills`
doesn't list `coffee`, run `/reload-skills`. In Codex CLI, check
`codex mcp get coffee`. Try this request with your workspace name,
replacing `/coffee` with `$coffee` in Codex.

```text
/coffee In Acme, show my unfinished tasks. Group them by project,
include links and count each task once across boards.
```

Check the workspace and assignee before relying on the list. For a
[report total](agents.md#report-my-current-open-task-count), also grant
`coffeeConnect.report.read`.
