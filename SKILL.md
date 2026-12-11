---
name: agent-handoff
description: Records what an agent did, where work stopped, and what comes next before a session/token ends, so the next agent (or session) can resume without re-discovering context. Also saves chats in a bounded buffer (last 50 messages) so conversations can resume coherently in OpenCode, ChatGPT, and other agents. Triggers on "handoff", "where did we leave off", "continue from", "track progress", "session state", "save chat", "load chat", "resume conversation", "buffer memory".
---

# Agent Handoff & Chat Memory Skill

## Overview

Context windows are finite and agents switch often. This skill keeps a single source of truth — `HANDOFF.md` at the project root — that records what has been done, what is in progress, what is blocked, and exactly where to continue. Every agent reads it first and updates it last.

**NEW — Chat memory / buffer memory:** The skill also saves recent conversation turns in a bounded rolling buffer (capped at 50 messages, oldest evicted first) so a session can be paused and resumed later — including in ChatGPT — without losing context. On the first call of a session, the skill asks whether to **auto-save every turn** or **save on demand** (only when you say "save chat").

## When to Use

- At the start of any session or after switching agents (read `HANDOFF.md` first).
- Before a session/token ends or before handing off to another agent (write/update `HANDOFF.md`).
- When work spans multiple agents or sessions.
- When resuming after an interruption.
- To save a conversation for later resumption (say "save chat").
- To load a previously saved conversation into a new agent/ChatGPT session (say "load chat").

**When NOT to use:** Trivial single-step tasks with no state to carry forward.

## The Handoff File

Location: `HANDOFF.md` at the project root (next to `AGENTS.md`). If the project designates another path, follow that.

It is the live state of the work. Keep it short, current, and honest. Never delete history silently — append a new dated entry or update the current one.

### Required Sections

```markdown
# Handoff — <project/task name>

Last updated: <ISO timestamp>
Updated by: <agent name>

## Current State
- Status: in-progress | blocked | complete
- Active agent: <name>
- Current task: <one-line description>
- Save mode: auto | on-demand | unset

## Work Completed
- [x] <task 1> — <brief note>
- [x] <task 2> — <brief note>

## Work In Progress
- [ ] <task> — <what's done so far, what remains>

## Files Changed
- `path/to/file` — <what changed>

## Decisions Made
- <decision and rationale>

## Blockers / Open Questions
- <blocker or question> — <owner if known>

## Next Steps (for the next agent)
1. <concrete next action>
2. <concrete next action>

## Resume Instructions
<Exact commands/steps to get running and continue.>
```

## Save Chats — Bounded Buffer Memory

The skill keeps a rolling buffer of recent messages and writes them to a chat log file so sessions resume coherently.

### Buffer rules (bounded memory, per AGENTS.md)

- **Cap:** 50 messages maximum.
- **Eviction:** When the buffer is full, the **oldest** message is evicted before adding the newest (FIFO).
- **Format:** JSONL — one message per line in `chat-history.jsonl`:
  ```jsonl
  {"role":"user","content":"...","timestamp":"2026-12-11T22:00:00Z"}
  {"role":"assistant","content":"...","timestamp":"2026-12-11T22:00:05Z"}
  ```
- **No secrets:** Never record API keys, tokens, passwords, or personal data in the buffer or log file.

### First-call save-mode prompt

On the **first call** of a session, if no save mode is recorded yet, the skill asks:

> How would you like to save chats?
> (a) Auto-save — append every turn to the buffer and flush to `chat-history.jsonl`.
> (b) On-demand — keep the buffer in memory; write to `chat-history.jsonl` only when you say "save chat".

Reply `a` or `b`. The choice is noted in `HANDOFF.md` under "Current State → Save mode" and remembered for the rest of the session.

- **Auto-save:** after each meaningful turn, append `{role, content, timestamp}` to the buffer; when the buffer hits 50 messages, evict the oldest before adding the newest; flush to `chat-history.jsonl`.
- **On-demand:** buffer stays in memory; nothing is written until you say "save chat", then the last 50 messages are flushed to `chat-history.jsonl`.

### Triggers

- `save chat` — flush the current buffer (last 50 messages) to `chat-history.jsonl`.
- `load chat` / `resume conversation` — read `chat-history.jsonl` and restore the last 50 messages as context for the new session. Useful when starting a ChatGPT conversation: paste the log so the model can continue coherently.
- `buffer memory` — show current buffer size, save mode, and oldest/newest message timestamps.

## Procedure

### On Start (read first)

1. Read `HANDOFF.md` if it exists.
2. Read `AGENTS.md` and current project status.
3. Confirm the active task and next step before doing anything else.
4. If `HANDOFF.md` is missing or stale, say so and ask whether to create it.
5. If no save mode is set for this session, ask the auto-save vs on-demand question.

### During Work

1. Keep the active task small and focused.
2. After each meaningful change, note progress (mentally or in the file).
3. If auto-save is on, each turn is appended to the buffer automatically.
4. If a problem appears, follow the agent work order: plan -> implementation -> test -> if problem -> plan and fix only the problem part -> re-test.

### Before Finishing / Switching (write last)

1. Update `HANDOFF.md` with the current state, completed work, files changed, decisions, blockers, and next steps.
2. Mark completed items with `[x]`; leave in-progress with `[ ]` and a note.
3. If on-demand, say "save chat" to flush the buffer to `chat-history.jsonl` before ending.
4. Write concrete resume instructions (commands to run, files to open).
5. Do not claim work is done unless verified.

## Rules

- One source of truth: `HANDOFF.md`. Do not scatter state across many files.
- Append or update; do not overwrite history without noting it.
- Buffer is bounded at 50 messages; oldest entries are evicted first.
- Never record secrets, tokens, or personal data.
- Be honest about what is unverified or broken.
- The next agent must be able to continue from `HANDOFF.md` alone.
- ChatGPT: paste `chat-history.jsonl` at the start of a new conversation to restore context.

## Red Flags

- Ending a session without updating `HANDOFF.md`.
- Handoff with no next steps or resume instructions.
- Claiming completion without verification.
- Overwriting a handoff that still has in-progress work without asking.
- Letting the buffer grow beyond 50 messages without evicting oldest entries.
- Recording secrets or personal data in `chat-history.jsonl`.

## Verification

Before claiming a handoff is complete:

- [ ] `HANDOFF.md` exists and is current.
- [ ] Work completed and in-progress are both listed.
- [ ] Files changed are listed.
- [ ] Next steps are concrete and ordered.
- [ ] Resume instructions are runnable.
- [ ] Save mode is set (auto or on-demand).
- [ ] Buffer cap is 50 messages with oldest-first eviction.
- [ ] No secrets recorded.
