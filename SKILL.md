---
name: agent-handoff
description: Records what an agent did, where work stopped, and what comes next before a session/token ends, so the next agent (or session) can resume without re-discovering context. Also saves chats in a bounded buffer (default 50 messages / 25 input-response pairs) preserving conversation order, so conversations can resume coherently in OpenCode, ChatGPT, and other agents. Always asks user confirmation (y/n) before loading, saving, clearing, or exporting chats. Triggers on "handoff", "where did we leave off", "continue from", "track progress", "session state", "save chat", "load chat", "resume conversation", "buffer memory", "export chat", "clear chat", "set cap".
---

# Agent Handoff & Chat Memory Skill

## Overview

Context windows are finite and agents switch often. This skill keeps a single source of truth — `HANDOFF.md` at the project root — that records what has been done, what is in progress, what is blocked, and exactly where to continue. Every agent reads it first and updates it last.

**Chat memory / buffer memory:** The skill also saves recent conversation turns in a bounded rolling buffer (default 50 messages, i.e. 25 input-response pairs) so a session can be paused and resumed later — including in ChatGPT — without losing context. Conversation order is preserved: each user input is saved immediately followed by the assistant response, so the back-and-forth flow stays intact.

**Always ask before acting:** The skill never loads, saves, clears, or exports your chat silently. It always prompts you for confirmation (`y` / `n`) first.

## When to Use

- At the start of any session or after switching agents (read `HANDOFF.md` first).
- Before a session/token ends or before handing off to another agent (write/update `HANDOFF.md`).
- When work spans multiple agents or sessions.
- When resuming after an interruption.
- To save a conversation for later resumption (say "save chat" — you'll be asked to confirm).
- To load a previously saved conversation into a new agent/ChatGPT session (say "load chat" — you'll be asked to confirm).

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
- Buffer cap: <number> (default 50)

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

- **Cap:** 50 messages maximum by default (25 input-response pairs). You can change it with `set cap <number>`.
- **Conversation order preserved:** Each user input is saved immediately followed by the assistant response. The log always reads as a real conversation: input → response → input → response.
- **Eviction:** When the buffer is full, the **oldest input-response pair** is evicted first (FIFO). A user turn is never separated from its response.
- **Format:** JSONL — one message per line in `chat-history.jsonl`:
  ```jsonl
  {"role":"user","content":"...","timestamp":"2026-12-11T22:00:00Z"}
  {"role":"assistant","content":"...","timestamp":"2026-12-11T22:00:05Z"}
  {"role":"user","content":"...","timestamp":"2026-12-11T22:01:00Z"}
  {"role":"assistant","content":"...","timestamp":"2026-12-11T22:01:05Z"}
  ```
- **No secrets:** Never record API keys, tokens, passwords, or personal data in the buffer or log file.

### First-call save-mode prompt

On the **first call** of a session, if no save mode is recorded yet, the skill asks:

> How would you like to save chats?
> (a) Auto-save — append every turn to the buffer and flush to `chat-history.jsonl` (you'll still be asked to confirm each save).
> (b) On-demand — keep the buffer in memory; write to `chat-history.jsonl` only when you say "save chat" (you'll be asked to confirm).

Reply `a` or `b`. The choice is noted in `HANDOFF.md` under "Current State → Save mode" and remembered for the rest of the session.

- **Auto-save:** after each meaningful turn, append `{role, content, timestamp}` to the buffer; when the buffer hits 50 messages, evict the oldest input-response pair before adding the newest; then ask to confirm before flushing to `chat-history.jsonl`.
- **On-demand:** buffer stays in memory; nothing is written until you say "save chat", then you're asked to confirm before the last 50 messages are flushed to `chat-history.jsonl`.

### Triggers (all ask for confirmation first)

| Trigger | What happens | Confirmation required |
|---------|--------------|----------------------|
| `save chat` | Flush the current buffer to `chat-history.jsonl` | Yes — *"Save current chat buffer to file? (y/n)"* |
| `load chat` / `resume conversation` | Read `chat-history.jsonl` and restore messages as context | Yes — *"Previous chat found. Load it as context? (y/n)"* |
| `export chat` | Copy the full chat log for you to paste elsewhere | Yes — *"Export full chat log? (y/n)"* |
| `clear chat` | Reset the buffer and delete `chat-history.jsonl` | Yes — *"Clear chat buffer and delete log file? (y/n)"* |
| `set cap <n>` | Change the buffer cap (default 50) | No |
| `buffer memory` | Show current cap, buffer size, save mode, oldest/newest timestamps | No |

**Auto-load on session start:** If `chat-history.jsonl` exists when a new session begins, the skill asks: *"Previous chat found. Load it as context? (y/n)"* — it only loads if you reply `y`.

## Procedure

### On Start (read first)

1. Read `HANDOFF.md` if it exists.
2. Read `AGENTS.md` and current project status.
3. Confirm the active task and next step before doing anything else.
4. If `HANDOFF.md` is missing or stale, say so and ask whether to create it.
5. If `chat-history.jsonl` exists, ask: *"Previous chat found. Load it as context? (y/n)"* — load only if `y`.
6. If no save mode is set for this session, ask the auto-save vs on-demand question.

### During Work

1. Keep the active task small and focused.
2. After each meaningful change, note progress (mentally or in the file).
3. If auto-save is on, each turn is appended to the buffer automatically (save still requires your confirmation).
4. If a problem appears, follow the agent work order: plan -> implementation -> test -> if problem -> plan and fix only the problem part -> re-test.

### Before Finishing / Switching (write last)

1. Update `HANDOFF.md` with the current state, completed work, files changed, decisions, blockers, and next steps.
2. Mark completed items with `[x]`; leave in-progress with `[ ]` and a note.
3. If on-demand, say "save chat" and confirm (`y`) to flush the buffer to `chat-history.jsonl` before ending.
4. Write concrete resume instructions (commands to run, files to open).
5. Do not claim work is done unless verified.

## Rules

- One source of truth: `HANDOFF.md`. Do not scatter state across many files.
- Append or update; do not overwrite history without noting it.
- Buffer is bounded (default 50 messages); oldest input-response pair is evicted first.
- **Always ask before acting:** never load, save, clear, or export without user confirmation (`y` / `n`).
- Never record secrets, tokens, or personal data.
- Be honest about what is unverified or broken.
- The next agent must be able to continue from `HANDOFF.md` alone.
- ChatGPT: paste `chat-history.jsonl` at the start of a new conversation to restore context.

## Red Flags

- Ending a session without updating `HANDOFF.md`.
- Handoff with no next steps or resume instructions.
- Claiming completion without verification.
- Overwriting a handoff that still has in-progress work without asking.
- Letting the buffer grow beyond the cap without evicting oldest entries.
- Recording secrets or personal data in `chat-history.jsonl`.
- Saving or loading chats without asking the user first.

## Verification

Before claiming a handoff is complete:

- [ ] `HANDOFF.md` exists and is current.
- [ ] Work completed and in-progress are both listed.
- [ ] Files changed are listed.
- [ ] Next steps are concrete and ordered.
- [ ] Resume instructions are runnable.
- [ ] Save mode is set (auto or on-demand).
- [ ] Buffer cap is set (default 50).
- [ ] Confirmation prompts are in place for load/save/clear/export.
- [ ] No secrets recorded.
