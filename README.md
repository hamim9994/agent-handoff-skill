# Agent Handoff & Chat Memory Skill

A lightweight OpenCode skill that keeps `HANDOFF.md` as a single source of truth — recording what an agent did, where work stopped, and what comes next — plus a **bounded chat buffer (last 50 messages)** so sessions resume coherently in OpenCode, ChatGPT, and other agents.

## Features

- **Handoff tracking:** `HANDOFF.md` with current state, completed/in-progress work, files changed, decisions, blockers, and resume instructions.
- **Bounded chat memory:** Rolling buffer capped at 50 messages; oldest evicted first (FIFO).
- **Save modes:** On first call, choose **auto-save** (every turn) or **on-demand** (only when you say "save chat").
- **ChatGPT-friendly:** Save to `chat-history.jsonl` and paste it into a new ChatGPT conversation to restore context.
- **Secret-free:** Never records API keys, tokens, or personal data.

## Quick Start

1. Install this skill in OpenCode (point to `SKILL.md` or copy into `.agents/skills/agent-handoff/`).
2. Invoke the skill: `agent-handoff`.
3. On the first call, pick a save mode: `a` (auto-save) or `b` (on-demand).
4. Before ending a session, update `HANDOFF.md` (and say "save chat" if on-demand).
5. To resume, read `HANDOFF.md` and/or paste `chat-history.jsonl` into the next agent/ChatGPT session.

## File Layout

| File | Purpose |
|------|---------|
| `SKILL.md` | The OpenCode skill definition (handoff + chat buffer). |
| `HANDOFF.md` | Generated at your project root — live work state. |
| `chat-history.jsonl` | Generated at your project root — last 50 messages (JSONL). |
| `chat-history.jsonl.example` | Example schema (empty log). |

## Chat Buffer Rules

- Cap: 50 messages.
- Eviction: oldest message removed first when full.
- Format: one JSON object per line (`{"role","content","timestamp"}`).
- Never store secrets, tokens, or personal data.

## Credits / AI Tools Used

- Built with OpenCode skill format.
- Buffer-memory design follows the bounded-recent-context pattern (cap + evict oldest) as described in the HACATHON_RUET agent instructions.

## License

[MIT](LICENSE)
