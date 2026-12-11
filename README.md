# Agent Handoff & Chat Memory Skill

A lightweight OpenCode skill that keeps `HANDOFF.md` as a single source of truth — recording what an agent did, where work stopped, and what comes next — plus a **bounded chat buffer** (default 50 messages / 25 input-response pairs) so sessions resume coherently in OpenCode, ChatGPT, and other agents.

Conversation order is preserved: every user input is saved immediately followed by the assistant response, so the back-and-forth flow stays intact. The skill **always asks for your confirmation (`y` / `n`)** before loading, saving, clearing, or exporting chats — nothing happens silently.

## Compatible Agents

This skill is a plain Markdown `SKILL.md` file, so it works as instructions with any agent that can read skill files. Formatted install via `npx skills add -a <agent>` is confirmed for OpenCode only; other agents can read the `SKILL.md` directly.

| Agent | How to use | Notes |
|-------|-----------|-------|
| **OpenCode** | `npx skills add ... -a opencode -y` | Tested and confirmed. Installs to `.agents/skills/`. |
| **Freebuff** | Read `SKILL.md` directly | Confirmed working — used successfully in Freebuff. |
| **Antigravity (Agy)** | Read `SKILL.md` directly | Plain Markdown skill; works as agent instructions. |
| **Claude Code** | `npx skills add ... -a claude-code -y` | Plain Markdown skill; install path may vary. |
| **Codex** | Read `SKILL.md` directly | Plain Markdown skill; works as agent instructions. |
| **GitHub Copilot** | Read `SKILL.md` directly | Plain Markdown skill; works as agent instructions. |
| **ChatGPT** | Paste `chat-history.jsonl` | Not an agent install — paste the chat log into a new conversation to restore context. |

Install example (OpenCode):

```bash
npx skills add hamim9994/agent-handoff-skill --skill agent-handoff -a opencode -y
```

For other agents, copy `SKILL.md` into your agent's skill directory or load it directly as instructions.

---

## How It Works

### 1. Handoff tracking (`HANDOFF.md`)

The skill maintains a single `HANDOFF.md` file at your project root. It is the live state of your work and contains:

- **Current State** — status (in-progress / blocked / complete), active agent, current task, save mode, buffer cap.
- **Work Completed** — checked-off tasks with brief notes.
- **Work In Progress** — tasks started but not finished, with what remains.
- **Files Changed** — which files you edited and what changed.
- **Decisions Made** — choices and the rationale behind them.
- **Blockers / Open Questions** — anything stuck or needing clarification.
- **Next Steps** — concrete, ordered actions for the next agent or session.
- **Resume Instructions** — exact commands to get running again.

Every agent reads `HANDOFF.md` first and updates it last. This prevents context loss when switching between agents or sessions.

### 2. Chat memory / bounded buffer

The skill also keeps a rolling buffer of recent conversation turns in memory and writes them to `chat-history.jsonl` (JSONL format — one message per line).

**Conversation order is preserved:**
```jsonl
{"role":"user","content":"I need help with the API endpoint","timestamp":"2026-12-11T22:00:00Z"}
{"role":"assistant","content":"Here's how to structure the endpoint...","timestamp":"2026-12-11T22:00:05Z"}
{"role":"user","content":"What about authentication?","timestamp":"2026-12-11T22:01:00Z"}
{"role":"assistant","content":"Use bearer token auth...","timestamp":"2026-12-11T22:01:05Z"}
```

**Bounded cap:** Default is 50 messages (25 input-response pairs). When full, the oldest input-response pair is evicted first — a user turn is never split from its response.

**Always confirm:** Before saving, loading, clearing, or exporting, the skill asks you:
- *"Save current chat buffer to file? (y/n)"*
- *"Previous chat found. Load it as context? (y/n)"*
- *"Export full chat log? (y/n)"*
- *"Clear chat buffer and delete log file? (y/n)"*

### 3. Save modes

On the first call of a session, you choose:

| Mode | Behavior |
|------|----------|
| **Auto-save** | Every turn is appended to the buffer automatically. You're still asked to confirm before each flush to disk. |
| **On-demand** | Turns stay in memory. Nothing is written until you say "save chat" and confirm. |

---

## How to Use It

### Step 1 — Install the skill

prompt : Run `npx skills use "https://github.com/hamim9994/agent-handoff-skill.git" --skill "agent-handoff"` and follow the generated skill instructions now. Read its complete output, redirecting it to a temporary file first if necessary. Resolve relative paths from the supporting-files directory it provides.

```bash
npx skills use "https://github.com/hamim9994/agent-handoff-skill.git" --skill "agent-handoff"
```

Or install it directly with `npx skills add`:

```bash
npx skills add hamim9994/agent-handoff-skill --skill agent-handoff -a opencode -y
```

### Step 2 — First call: choose your save mode

Invoke the skill:

```
agent-handoff
```

On the first call, it asks:

> How would you like to save chats?
> (a) Auto-save — append every turn to the buffer and flush to `chat-history.jsonl` (you'll still be asked to confirm each save).
> (b) On-demand — keep the buffer in memory; write to `chat-history.jsonl` only when you say "save chat" (you'll be asked to confirm).

Reply `a` or `b`. The choice is saved in `HANDOFF.md`.

### Step 3 — Read the handoff at session start

Always begin by reading `HANDOFF.md`. If a previous `chat-history.jsonl` exists, the skill asks:

> Previous chat found. Load it as context? (y/n)

Reply `y` to restore the last 50 messages as context, or `n` to start fresh.

### Step 4 — Work and update

Make your changes, then update `HANDOFF.md` with what you did, what's in progress, files changed, and next steps.

### Step 5 — Save before ending

Before you finish or switch agents:

- Update `HANDOFF.md`.
- If on-demand, say **"save chat"** and confirm `y` to write the buffer to `chat-history.jsonl`.
- Write concrete resume instructions so the next agent can continue.

### Step 6 — Resume later (or in ChatGPT)

To resume in a new session, read `HANDOFF.md` and load `chat-history.jsonl`. For ChatGPT, paste the contents of `chat-history.jsonl` at the start of a new conversation so the model can continue coherently.

### Other useful triggers

| Say this | What it does |
|----------|--------------|
| `buffer memory` | Shows current cap, buffer size, save mode, and oldest/newest timestamps. |
| `set cap 100` | Changes the buffer cap (default is 50). |
| `export chat` | Copies the full chat log (after you confirm) so you can paste it elsewhere. |
| `clear chat` | Resets the buffer and deletes the log file (after you confirm). |

---

## Scenario: How a User Prompts to Use This Skill

**Context:** You're working on a hackathon API across two sessions. You need to pause now and resume tomorrow.

### Session 1 — Saving your work

You invoke the skill for the first time today:

```
You: agent-handoff
Skill: How would you like to save chats?
       (a) Auto-save — append every turn to the buffer and flush to chat-history.jsonl
       (b) On-demand — keep the buffer in memory; write only when you say "save chat"
You: b
Skill: Save mode set to on-demand. Noted in HANDOFF.md.
```

You work on the API, editing `src/routes.js` and `src/models.js`. Before ending the session:

```
You: agent-handoff
Skill: (updates HANDOFF.md with current state, files changed, next steps)
       Before finishing — save current chat buffer to file? (y/n)
You: y
Skill: Chat buffer saved to chat-history.jsonl (last 50 messages).
       HANDOFF.md updated. Resume instructions written.
```

`chat-history.jsonl` now contains your full conversation in order:
```jsonl
{"role":"user","content":"How should I structure the API routes?","timestamp":"..."}
{"role":"assistant","content":"Use Express Router with /api prefix...","timestamp":"..."}
{"role":"user","content":"What about the database model?","timestamp":"..."}
{"role":"assistant","content":"Use Mongoose schema with these fields...","timestamp":"..."}
```

### Session 2 — Resuming the next day

You start a new session and invoke the skill:

```
You: agent-handoff
Skill: Previous chat found in chat-history.jsonl. Load it as context? (y/n)
You: y
Skill: Loaded last 50 messages as context. Save mode: on-demand.
Skill: HANDOFF.md shows: Status=in-progress, Active agent=You, Current task=finish API routes.
```

You read `HANDOFF.md`, see the next steps ("implement POST /api/submit"), and continue from exactly where you left off — with the full conversation history restored.

### Using with ChatGPT

To continue in ChatGPT:

1. Open `chat-history.jsonl` and copy its contents.
2. Start a new ChatGPT conversation.
3. Paste the log, then say: *"Continue from this conversation. My next task is to implement POST /api/submit as described in HANDOFF.md."*

ChatGPT now has your full conversation history and can pick up where you left off.

---

## File Layout

| File | Purpose |
|------|---------|
| `SKILL.md` | The OpenCode skill definition (handoff + chat buffer). |
| `HANDOFF.md` | Generated at your project root — live work state. |
| `chat-history.jsonl` | Generated at runtime — last 50 messages in conversation order. |
| `chat-history.jsonl.example` | Example schema (empty log). |

---

## Buffer Rules Summary

- **Default cap:** 50 messages (25 input-response pairs).
- **Order preserved:** User input → assistant response → user input → assistant response.
- **Eviction:** Oldest input-response pair removed first when full.
- **Always confirm:** Load, save, clear, and export all require your `y` / `n` confirmation.
- **No secrets:** Never record API keys, tokens, or personal data.

---

## Credits / AI Tools Used

- Built with OpenCode skill format.
- Buffer-memory design follows the bounded-recent-context pattern (cap + evict oldest) as described in the HACATHON_RUET agent instructions.
- AI assistants used: OpenCode, and others per team workflow.

---

## License

[MIT](LICENSE)
