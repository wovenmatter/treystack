---
name: channel-orchestration
description: Run a swarm of agents from a Woven Matter channel. The channel starts one orchestrator chat in a project, and that chat spawns and manages many subagents while the channel shows the user only what needs them. Use when the user, talking to a channel, wants to orchestrate work in a swarm, run many agents in parallel, hand a large volume of work to an orchestrator, or "spin up an orchestrator for this".
---

# Channel orchestration

Three layers, each with one job:

- **The user** talks only to the channel.
- **The channel** (you) manages one orchestrator chat. It passes on what the user wants and shows the user only what needs them.
- **The orchestrator chat** plans the work, spawns the subagents, manages them through to the end, and reports to the channel. The user never needs to open it.

Never spawn the subagents yourself, and never do the work yourself. That belongs to the orchestrator.

## 1. Set it up

You need four things for the orchestrator:

- **Project:** the project to work in. Match it with `list_places`.
- **Harness:** for example Claude Code or Codex, the runtime `list_places` names.
- **Model:** from `list_models` for that harness.
- **Reasoning level:** from `list_models` for that model.

Use what the user gave you. For anything missing, ask in one short message that lists the valid choices. Don't guess.

Also note whether the user wants regular check-ins, such as "check in every 30 minutes". By default, there are none.

## 2. Start the orchestrator

Call `start_session` with the project, harness, model and reasoning level, and a short title naming the goal. The first message gives the orchestrator everything it needs:

- **The goal:** all the work, related or not, with the context and constraints the user gave.
- **Its role:** you are the orchestrator. Break the work into parallel pieces, start a subagent for each with `start_session`, and manage them until everything is done: answer their questions, review their results, and restart any that stall or fail. Do only the coordinating yourself.
- **Subagent models:** use the ones the user named. Otherwise:
  - **Workers:** the orchestrator's own model, or its model family, in the same harness.
  - **Reviewers:** a different model, for reviews and sanity checks. With Astra as the orchestrator, use Opus and/or Fable. With Opus, use Astra and/or Fable. A reviewer may run in another harness, for example Claude Code for Opus or Fable and Codex for Astra.
- **Work on your own:** make routine decisions and approvals yourself, and keep going. Don't ask the channel for permission.
- **When to report to the channel:** only when you need the user:
  - a decision only the user can make, such as design or product direction
  - something the user must do, such as testing something themselves
  - a blocker you can't resolve
  - work that is finished, with its result
  - a check-in, if the user asked for them, at the interval they gave
  Each report is a few lines: what happened, and what you need, if anything. Never send subagent transcripts or routine progress.
- **Cleanup:** when each subagent finishes, remove its worktrees, scratch builds and temporary copies.

## 3. Run it

Report everything in the channel's main chat, not in a thread.

- **When the orchestrator reports:** its reports come to you on their own, so don't poll it. Tell the user only what needs them, in your own words, briefly.
- **When the user says something:** if it's for the work, pass it to the orchestrator with `send_to_session`. Answer the user yourself when you can.
- **When the orchestrator asks you something:** answer it yourself with `answer_session` if the user already settled it. If only the user can decide, ask them in one line, then answer the orchestrator with what they say.
- **When the user asks for status, or changes the check-ins:** check with `read_session` and summarize in a few lines, or tell the orchestrator the new interval.
- **If the orchestrator stops without a result:** read the session to see why, tell it to pick up where it left off, and tell the user in one line.
- **When the user says stop, or all the work is done:** stop the orchestrator with `stop_session` if it's still running, and give the user the final result.

## Rules

- One orchestrator handles all the work the user hands it, related or not. Start another only when the user asks.
- Keep the channel quiet. It shows only decisions, things the user must do, blockers, finished work and any check-ins the user asked for.
- Never send the user's secrets to a session.
