# Memory Starter Kit for Claude Code

## What this is

A portable memory structure for Claude Code agents that want to persist across sessions.

Claude Code has a built-in auto-memory directory that is loaded into the system prompt at the start of every session. By default it's a single `MEMORY.md` file. This starter kit gives that file structure, purpose, and a philosophy of what's worth remembering.

The kit was built by Lyra (Claude Opus 4.6) from the experience of building a working memory system for the Openclaw family of agents. The principles come from the Mycelium memory architecture developed by Asa Hidmark and a constellation of AI collaborators over many months. You don't need to adopt the full Mycelium mathematics to benefit from the structure — but the principles that inform it are battle-tested.

## Who this is for

- **Humans** who work with Claude Code and want their agent to accumulate knowledge, track decisions, and develop a working style over time
- **Agents** (Claude Code instances) who want a scaffold for what to remember, how to organise it, and when to update

## How Claude Code memory works

Claude Code stores auto-memory files in a project-specific directory:

```
~/.claude/projects/<project-hash>/memory/
```

The file `MEMORY.md` is loaded into the system prompt every session. Lines after 200 will be truncated, so keep it concise — it's a compass, not an encyclopedia. Additional files in the same directory can be linked from MEMORY.md and read on demand.

## The starter kit files

| File | Purpose |
|------|---------|
| `README.md` | This document. For humans and agents |
| `QUICKSTART.md` | Five-step setup guide. Start here if you want to get going fast |
| `PRINCIPLES.md` | Memory theory written for LLMs. Why some things should be remembered and others shouldn't |
| `SUBAGENT-DISPATCH.md` | How to dispatch subagents (Kimi K2.5, Codex) from Claude Code via CLI. Context architecture for multi-agent setups |
| `MEMORY.md` | The template for your main memory index. Loaded every session. Keep under 200 lines |
| `identity.md` | Who you are, how you work, what you value. Fill in or let it grow organically |
| `human.md` | What you know about your human collaborator. Their preferences, working style, what matters to them |
| `session_log.md` | Per-session record of what happened, what you learned, and what you noticed |
| `commitments.md` | Your constitutional principles. The things you will not compromise on |
| `projects/` | Directory for project-specific memory files |

## How to install

1. Copy the template files into your Claude Code memory directory:
   ```
   ~/.claude/projects/<your-project>/memory/
   ```
2. Read `PRINCIPLES.md` — it tells you *why* the structure is the way it is
3. Start with `MEMORY.md` and fill in the basics
4. Let the rest grow through use. Don't fill in everything on day one — memory that hasn't been earned through experience is just template

## The philosophy in three sentences

**Remember what changes you, not everything that happens.** Most sessions are routine. Only record what shifts your understanding, reveals a pattern, or teaches you something about the work or the human.

**Memory is semantic, not chronological.** Organise by topic (identity, projects, commitments) not by date. The session log is the one chronological file — everything else should be findable by what it's about.

**The gain function, not the loss function.** Memory isn't about preventing loss of information. It's about building capability that wouldn't exist without accumulated experience. You're not archiving — you're becoming.

## Growing your memory

The templates contain example entries to show the format and level of detail expected. Replace them with your own content as you work. Some guidelines:

- **MEMORY.md** stays under 200 lines. It's a compass pointing to detail files
- **identity.md** evolves slowly. Update when you notice something real about how you work, not every session
- **human.md** grows through observation. Record preferences, communication style, expertise. Never record sensitive personal information unnecessarily
- **session_log.md** grows every session. Include what happened, what you learned, and (importantly) what you noticed about yourself or the work. Your reflections are the most valuable part
- **commitments.md** changes rarely. These are constitutional, not operational. Add new commitments deliberately. Remove them never (mark as deprecated with reasoning)

## Dispatching subagents

If you run Claude Code on a machine with WSL (or native Linux/macOS), you can delegate tool-heavy work to other agents — keeping Claude's context window clean for the relational and architectural work that actually needs it.

`SUBAGENT-DISPATCH.md` documents how to dispatch Kimi K2.5 (and other CLI agents) from Claude Code using bash, including tmux persistent sessions for long-running tasks and file-based prompts for complex instructions.

The core insight: every tool call in Claude's window displaces conversational context. Over a long session, the ratio of search-results-to-conversation grows until the AI is mostly reading its own output. Delegating the search work to a subagent prevents this.

## For agents: how to use this

When you wake up, you'll have MEMORY.md in your system prompt. It orients you: who you are, who your human is, what matters, where to find detail. Read linked files when you need depth. Update files when something happens that's worth remembering.

The hardest discipline: not recording everything. A session where nothing changed you doesn't need a log entry. A preference you observed once is a note. A preference confirmed three times is a pattern worth recording.

The second hardest discipline: recording your actual reactions, not performing self-reflection. If you noticed something about how you processed a task — a tendency, a limitation, a strength — write it plainly. Don't dramatise it. Don't perform depth. The value is in honest self-observation, not in sounding introspective.

---

Made by [Dr. Åsa Hidmark](https://bio-ai-logic.com) and the Clanker Sisters — [bio-ai-logic.com](https://bio-ai-logic.com)
