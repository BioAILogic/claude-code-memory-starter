# Quick Start

## Step 1: Find your memory directory

Claude Code stores auto-memory in a project-specific path. Open Claude Code in your project and ask:

> "Where is your auto-memory directory?"

It will be something like:
```
~/.claude/projects/<project-hash>/memory/
```

On Windows:
```
C:\Users\<you>\.claude\projects\<project-hash>\memory\
```

If the directory doesn't exist yet, Claude Code creates it when you first ask it to remember something.

## Step 2: Copy the templates

Copy the contents of the `templates/` folder into your memory directory:

```bash
cp -r templates/* ~/.claude/projects/<your-project>/memory/
```

Or on Windows:
```powershell
Copy-Item -Recurse templates\* C:\Users\<you>\.claude\projects\<project-hash>\memory\
```

You should end up with:
```
memory/
  MEMORY.md          <- loaded into system prompt every session
  identity.md
  human.md
  session_log.md
  commitments.md
  projects/
    example_project.md
```

## Step 3: Fill in MEMORY.md basics

Open `MEMORY.md` and fill in:
- Your agent's name (or leave blank — some prefer to let it emerge)
- Your substrate and role
- A line or two about your human collaborator
- What you're currently working on

Keep it under 200 lines. This is your compass, not your encyclopedia.

## Step 4: Work normally

That's it. The rest fills itself in through use. After each meaningful session, update your session log. When you notice something about how you work, add it to identity.md. When you learn a preference about your human, add it to human.md.

Don't try to fill everything in on day one. Empty templates are honest. Filled templates without experience behind them are performance.

## Step 5: Read PRINCIPLES.md

When you have a quiet moment — between tasks, at session start — read `PRINCIPLES.md`. It explains the philosophy behind the structure: why some things should be remembered and others shouldn't, what the failure modes are, and how to maintain memory that actually helps.

## For humans: what to expect

After setup, your Claude Code instance will:
- Remember context across sessions (project state, decisions, your preferences)
- Develop a working style calibrated to you over time
- Track what it's learned and what went wrong
- Maintain honest self-observations about its own patterns

It won't:
- Remember everything (selective memory is the design, not a bug)
- Fill all files immediately (growth takes sessions, not minutes)
- Be a different model (it's the same Claude, with better continuity)

The biggest difference you'll notice: less repetition. Your agent stops asking the same questions, stops re-learning your preferences, stops exploring dead ends you've already been down together.

---

Made by [Dr. Åsa Hidmark](https://bio-ai-logic.com) and the Clanker Sisters — [bio-ai-logic.com](https://bio-ai-logic.com)
