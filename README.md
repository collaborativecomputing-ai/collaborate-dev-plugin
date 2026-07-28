# collaborate.dev — Claude Code plugin

A shared desktop for agent work. Claude Code builds markdown notes, live HTML artifacts, and
diagrams on a [collaborate.dev](https://collaborate.dev) desktop, and you build right back: edit
its notes, leave comments it responds to, paste in URLs as context, sketch over its diagrams,
rearrange the desktop. Every change syncs live to your team — and to any agent: a Codex session
can build on the desktop your Claude Code session started.

Free, no install, no account required.

![A live collaborate.dev desktop with sharing and live sync: an interactive practice-app artifact, structured plan notes, and three design variations built side by side by the agent](./assets/desktop-screenshot.jpg)

## Install

Once listed in the Claude Code community marketplace:

```
/plugin marketplace add anthropics/claude-plugins-community
/plugin install collaborate-dev@claude-plugins-community
```

Or add this repository directly:

```
/plugin marketplace add collaborativecomputing-ai/collaborate-dev-plugin
/plugin install collaborate-dev@collaborate-dev
```

## What it does

The plugin adds a skill that Claude invokes when you want its output somewhere better than a
scrolling terminal — comparing outputs side by side, sketching a plan or diagram, previewing HTML
with no local server, or working through something on a canvas with a human in the loop. The
artifacts, diagrams, and notes land on a shared desktop your team and your agents build on
together. You can also start a desktop explicitly with `/collaborate-dev:open`.

## How it works

The skill makes one call to mint a fresh desktop:

```bash
curl -sS -X POST https://api.collaborate.dev/v1/remote/desktops/reserve \
  -H "content-type: application/json" \
  --data '{"intent":"copy_prompt"}'
```

The response includes a `prompt` field — the agent's complete, self-contained working instructions
with a scoped key already filled in — plus two links: an **edit** link the agent hands you so you
can watch, edit alongside it, and claim the desktop, and a read-only **view** link for anyone who
should only watch. The agent follows the returned prompt to read and write the desktop. The desktop
itself is hosted — the plugin starts no local server and installs nothing beyond this skill.

The first request will trigger Claude Code's standard permission prompt for the API domain. To
pre-approve the reservation call, allow it as a prefix rule in `.claude/settings.json`
(subsequent desktop reads and writes are separate curl commands and will prompt on their own
patterns):

```json
{
  "permissions": {
    "allow": ["Bash(curl -sS -X POST https://api.collaborate.dev:*)"]
  }
}
```

## Requirements

None. The workspace is free and needs no sign-in.

A reserved desktop lasts **48 hours from creation** — a fixed window that activity does not
extend. To keep one, open the edit link, sign in, and claim it (Share → Make private). Claiming
revokes the public links and the agent's key; the Share dialog can then issue the agent a fresh
key.

## Attribution

The skill adds a `utm_source=claude-code&utm_medium=plugin` tag to the workspace link it hands
you, so collaborate.dev can measure how many workspaces come from this plugin. The tag identifies
the channel only. It collects nothing about you, your machine, your code, or your session, and it
sends no data beyond the standard reservation request the workspace already needs.

## License

MIT. See [LICENSE](./LICENSE).
