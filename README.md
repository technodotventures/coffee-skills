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

From the root of this checkout, run the following to install for your account.
The command leaves an existing skill in place.

```sh
dest="$HOME/.claude/skills/coffee"
if [ -e "$dest/SKILL.md" ] || [ -L "$dest/SKILL.md" ]; then
  printf 'Kept existing %s/SKILL.md\n' "$dest"
else
  mkdir -p "$dest" && cp -n skills/coffee/SKILL.md "$dest/"
fi
```

For a project install, set `dest` to the project's `.claude/skills/coffee`
directory instead. If a skill already exists there, compare it with the
checkout before updating it.

Open Claude Code in the connected project and try this read-only request.

```text
/coffee Show my unfinished tasks. Group them by project and include links.
```

Check that the results belong to the intended workspace and include only
tasks assigned to you. The [worked examples](agents.md#worked-examples)
cover board changes, meeting notes and Coffee agents.
