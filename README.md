# Coffee for Claude Code and MCP clients

Use [Coffee](https://meetcoffee.ai) to find tasks, turn meeting decisions into
board updates and prepare client drafts for review.

## Connect Coffee

Follow the [connection guide](agents.md#connect) for Claude Code, Codex,
Cursor, ChatGPT, Claude or a custom MCP client. Choose the endpoint for your
client and region. Review the permissions in your browser. Read access to
workspace content is enough for the task example below.

## Install the Claude Code skill

The [Coffee skill](skills/coffee/SKILL.md) adds `/coffee` to Claude Code.
Installing it and connecting to Coffee are separate steps.

From the root of this checkout, install the skill for your account. The
command uses Claude Code's configuration directory and preserves an existing
skill. For a project install, replace the first line with
`dest="/path/to/your/project/.claude/skills/coffee"` using your project path.

```sh
dest="${CLAUDE_CONFIG_DIR:-${HOME:?}/.claude}/skills/coffee"
if [ -e "$dest/SKILL.md" ] || [ -L "$dest/SKILL.md" ]; then
  printf 'Kept existing %s/SKILL.md\n' "$dest"
else
  mkdir -p "$dest" && cp -n skills/coffee/SKILL.md "$dest/"
fi
```

If the command kept an existing file, compare it with the checkout before
updating it.

## Check the installation

Open Claude Code in the project where you added the server. Check that
`/skills` lists `coffee` and `/mcp` shows a connected Coffee server, then try
this read-only request.

```text
/coffee Show my unfinished tasks. Group them by project and include links.
```

Check that the results belong to the intended workspace and include only
tasks assigned to you. The [worked examples](agents.md#worked-examples)
cover board changes, meeting notes and Coffee agents.
