<p align="center">
  <a href="https://meetcoffee.ai"><img src="https://raw.githubusercontent.com/technodotventures/.github/main/profile/cards/coffee-skills.png" width="560" alt="Coffee: agent skills and MCP setup"></a>
</p>

# Coffee for MCP clients

Use [Coffee](https://meetcoffee.ai) to find tasks, summarize meetings and
prepare client drafts. **Already connected?** [Choose your workspace](agents.md#choose-the-workspace)
or go straight to the [worked examples](agents.md#worked-examples).

## Connect Coffee

| Client | Connection | Setup |
| --- | --- | --- |
| Claude Code, Codex CLI or Cursor | Full gateway | [Client settings and regional URLs](agents.md#claude-code-codex-and-cursor) |
| ChatGPT or Claude | Directory connector | [Connect your account](agents.md#chatgpt-and-claude-connectors) |
| Custom MCP client | Full gateway | [Streamable HTTP and OAuth](agents.md#custom-clients) |

For a first task lookup, request only `coffeeConnect.workspace.read`.
Review the [permissions](agents.md#permissions) before signing in.
A single connection can reach multiple workspaces.

## Check the connection

In Claude Code or Codex CLI, open `/mcp` in the target project and check
that Coffee exposes `ListMyWorkspaces`. The directory connector exposes
`list_workspaces`. Try this read-only request with your workspace name.

```text
In Acme, show my unfinished Coffee tasks. Group them by project, link
each task and count each task once overall. Flag any incomplete results.
```

Check the workspace and assignee in the answer. For a
[report total](agents.md#report-my-current-open-task-count), also grant
`coffeeConnect.report.read`.

## Install the Coffee skill

The optional [skill](skills/coffee/SKILL.md) adds `/coffee` in Claude Code
and `$coffee` in Codex. The MCP connection controls access.

Run this block from the repository root for a personal Claude Code install.
For another destination, replace the `dest` line using the table below.

```sh
(
  dest="${CLAUDE_CONFIG_DIR:-${HOME:?}/.claude}/skills/coffee"
  if [ -e "$dest/SKILL.md" ] || [ -L "$dest/SKILL.md" ]; then
    printf 'Kept existing %s/SKILL.md\n' "$dest"
  else
    set -C
    mkdir -p "$dest" && cat > "$dest/SKILL.md" &&
      printf 'Installed %s/SKILL.md\n' "$dest"
  fi
) < skills/coffee/SKILL.md
```

| Install for | Replacement line |
| --- | --- |
| [Codex, personal](https://learn.chatgpt.com/docs/build-skills) | `dest="${HOME:?}/.agents/skills/coffee"` |
| Claude Code, one project | `dest="/path/to/project/.claude/skills/coffee"` |
| Codex, one project | `dest="/path/to/project/.agents/skills/coffee"` |

For project installs, substitute the project's absolute path. If a skill
already exists, compare it with the [current skill](skills/coffee/SKILL.md)
before replacing it.

Look for `coffee` in `/skills`. If missing, run `/reload-skills` in Claude Code
or restart Codex. Prefix the request above with `/coffee` or `$coffee`
to invoke it explicitly.

---

Questions or problems? [Open an issue](https://github.com/technodotventures/coffee-skills/issues) or [contact us](https://techno.meetcoffee.ai/forms/HwE4bWORqBSXcR). Built by [Techno Ventures](https://techno.ventures).
