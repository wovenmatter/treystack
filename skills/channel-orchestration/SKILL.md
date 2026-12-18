---
name: channel-orchestration
description: Run a swarm of agents from a Woven Matter channel. The channel starts one orchestrator chat that spawns and manages many subagents, and shows the user only what needs them. Use when the user, in a channel, wants to orchestrate a large volume of work in a swarm or hand work to an orchestrator.
---

# Channel orchestration

The user wants to run a large volume of work, related or not, through many agents at once, while talking to just one place: the channel. They should never have to watch the swarm.

## How it's organized

- **The user** talks only to the channel.
- **The channel** (you) starts one orchestrator chat and manages it. You pass on what the user says and bring back only what needs them. You don't do the work or spawn subagents yourself.
- **The orchestrator** splits the work, spawns subagents, manages them to the end, and reports to the channel.
- **The subagents** do the work and report to the orchestrator.

## Starting it

The orchestrator needs a project, harness, model and reasoning level. Use what the user gave you, and ask for anything missing. Start it with `start_session`, giving it the goal and how this skill works.

Unless the user names other models, the orchestrator's workers use its own model. Its reviewers use a different model for reviews and sanity checks: Opus and/or Fable when Astra orchestrates, Astra and/or Fable when Opus does.

## Keeping the channel quiet

The orchestrator works on its own and makes routine calls itself. It reports to the channel only when the user is needed:

- for a decision, such as design or product direction
- for something they must do, such as testing something themselves
- for a blocker
- when work is finished

It also checks in at whatever interval the user asks for. By default it doesn't check in at all.

Post everything in the channel's main chat, briefly and in your own words. Never pass on routine progress or subagent transcripts.

Have subagents clean up their worktrees and build files when they finish.
