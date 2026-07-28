# collaborate.dev plugin for Claude Code

A shared desktop for agent work. Claude Code builds markdown notes, live HTML artifacts, and
diagrams on a [collaborate.dev](https://collaborate.dev) desktop, and you edit the same surface
it does: leave a comment on its plan and it answers, or sketch over its diagram and it redraws.
Changes sync live to everyone with the desktop open, teammates and other agents alike. A Codex
session can pick up the desktop your Claude Code session started.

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

The plugin adds a skill that Claude invokes when its work is easier to see than to scroll, like
a comparison laid out side by side or an HTML preview that would otherwise need a local server.
The artifacts, diagrams, and notes land on a shared desktop your team and your agents build on
together. You can also start a desktop explicitly with `/collaborate-dev:open`.

## Use cases

**Team feature planning.** A planning meeting can start with everyone sketching on the same
canvas while the agent writes up what takes shape. Discussion continues in comments that the
agent answers, and competing approaches get working prototypes side by side. When it's time to
build, the implementing agent starts by reading the plan and discussion off the desktop.

**Plans as interactive mini-apps.** Some state is clumsy to hold in text. The agent can build a
trip plan as a small app instead, an itinerary you flip through with a budget that recalculates
as the plan changes. 

**Research grounded in full sources.** Paste a URL onto the desktop, or have the agent fetch one,
and the full text of the paper or article is cached there as a note. A literature review written
from those notes quotes the cached text, and every citation sits on the desktop where you can
check it.

**Study material for your kids.** Give the agent texts you trust and it turns them into
explainers pitched at the right age, or into quizzes your kid can click through. Each one shares
as a link that opens like an app on your phone, made from material you chose.

**Note-taking for realtime voice sessions.** A voice conversation only holds what fits in working
memory. With a desktop attached, the agent takes notes and places artifacts while you talk, and
the record is there to review after the conversation ends.

**A status board for long-running agent work.** On a long task, many agents use the desktop as
their hub, posting what they are working on and pinning intermediate results in a form both
humans and agents can read. You glance at the board to see progress; the agents read it to stay
out of each other's way.

## How it works

The skill makes one call to mint a fresh desktop:

```bash
curl -sS -X POST https://api.collaborate.dev/v1/remote/desktops/reserve \
  -H "content-type: application/json" \
  --data '{"intent":"copy_prompt"}'
```

The response carries a `prompt` field holding the agent's complete working instructions, with a
scoped key already filled in, and the agent follows that prompt to read and write the desktop. It
also carries two links. The **edit** link is the one the agent hands you: it is where you work
alongside the agent and where you can claim the desktop. The **view** link is read-only, for
anyone who should just watch. Everything the plugin adds to your machine is this skill; the
desktop itself is hosted.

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

A reserved desktop lasts **48 hours from creation**, a fixed window that activity does not
extend. To keep one, open the edit link, sign in, and claim it (Share → Make private). Claiming
revokes the public links and the agent's key; the Share dialog can then issue the agent a fresh
key.

## Attribution

The skill adds a `utm_source=claude-code&utm_medium=plugin` tag to the workspace link it hands
you, so collaborate.dev can count how many desktops come from this plugin. The tag names the
channel and carries no other information, and the only request sent is the reservation the
workspace already needs.

## License

MIT. See [LICENSE](./LICENSE).
