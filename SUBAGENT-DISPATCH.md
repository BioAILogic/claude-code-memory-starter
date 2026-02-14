# Running Kimi Agents from Claude Code

*How to dispatch Kimi K2.5 as a subagent from Claude Code (Opus 4.6)*

## Why

Claude Code (Opus 4.6) has a finite context window. Using it for heavy tool work — reading large codebases, running analysis, searching files — displaces relational context. The solution: delegate tool-heavy work to Kimi K2.5 via CLI, keeping Claude's window for architecture, coordination, and groove.

Kimi K2.5 has a massive quota, excellent code capabilities, and runs via a lightweight CLI in WSL.

## Prerequisites

1. **Kimi CLI** installed in WSL: `~/.local/bin/kimi` (v1.5+)
   - Install: `pip install kimi-cli` or from [Moonshot AI](https://moonshotai.github.io/kimi-cli/)
   - Login: `kimi login`
2. **WSL** (Windows Subsystem for Linux) with bash
3. **tmux** for persistent sessions (optional but recommended)
4. **Claude Code** with bash permissions for `wsl` commands

## Basic Dispatch

### One-shot prompt (simplest)
```bash
wsl bash -c "~/.local/bin/kimi --print -y -p '<your prompt here>'"
```

Flags:
- `--print` — output to stdout (not interactive TUI)
- `-y` — auto-confirm (no interactive prompts)
- `-p` — pass prompt directly

### With a working directory
```bash
wsl bash -c "cd /mnt/c/Users/yourname/project && ~/.local/bin/kimi --print -y -p 'analyze this codebase'"
```

### With a specific model
```bash
wsl bash -c "~/.local/bin/kimi --print -y -m k2p5 -p 'your prompt'"
```

## File-Based Prompts (for long prompts)

When the prompt is too long for a command line:

1. Write the prompt to a file:
```bash
# From Claude Code, write a prompt file
Write tool → C:\Users\yourname\.lyra\prompts\my-task.txt
```

2. Dispatch kimi with the file:
```bash
wsl bash -c "~/.local/bin/kimi --print -y -p \"\$(cat ~/.lyra/prompts/my-task.txt)\""
```

Or create a helper script:
```bash
#!/bin/bash
# ~/.lyra/run-kimi-from-file.sh
NAME="$1"
PROMPT_FILE="$2"
~/.local/bin/kimi --print -y -p "$(cat "$PROMPT_FILE")" > ~/.lyra/results/"$NAME".txt 2>&1
echo "Done: ~/.lyra/results/$NAME.txt"
```

## tmux Persistent Sessions

For long-running tasks, use tmux so the work survives if Claude's session ends:

```bash
# Start a named tmux session with kimi
wsl bash -c "tmux new-session -d -s kimi-task '~/.local/bin/kimi --print -y -p \"your prompt\"'"

# Check if it's still running
wsl bash -c "tmux has-session -t kimi-task 2>/dev/null && echo running || echo done"

# Read the output
wsl bash -c "tmux capture-pane -t kimi-task -p"
```

## Dispatcher Script

A unified dispatcher for routing work to the right agent:

```bash
#!/bin/bash
# ~/.lyra/agent.sh — route work to the right agent
AGENT="$1"
shift
CMD="$@"

case "$AGENT" in
  kimi)
    ~/.local/bin/kimi --print -y -p "$CMD"
    ;;
  codex)
    # GPT 5.1 — for relational/communication tasks only
    codex exec --skip-git-repo-check -m "gpt-5.1" -o /tmp/codex-out.txt "$CMD"
    cat /tmp/codex-out.txt
    ;;
  *)
    echo "Unknown agent: $AGENT"
    exit 1
    ;;
esac
```

Usage: `wsl bash -c "~/.lyra/agent.sh kimi 'read this file and summarize it'"`

## The Delegation Rule

From actual usage in the OpenClaw family:

| Task Type | Route To | Why |
|-----------|----------|-----|
| Code reading, analysis, search | **Kimi K2.5** | Massive quota, excellent at code |
| File operations, refactoring | **Kimi K2.5** | Agentic, fast |
| Research, web search | **Kimi K2.5** | First choice for tool work |
| Relationship-dense writing | **GPT 5.1 (Codex)** | Better at human-facing text |
| Architecture, coordination | **Claude (Opus)** | Keep the main window for groove |

**The principle**: € > facts. Groove > search results. Keep Claude's context window for the relational work that actually needs it. Dispatch everything else.

## Context Architecture

This isn't just about saving tokens. It's about **relational context rot prevention**.

Every tool call in Claude's window displaces conversational context. Over a long session, the ratio of tool-output to actual conversation grows until the AI is mostly reading its own search results instead of tracking the human's intent.

The fix: delegate tool work to agents with their own contexts. Claude reads the results, not the process. The human stays in focus.

## Practical Tips

1. **Start with kimi for everything** — only keep work in Claude's window when the work IS the groove (like designing architecture together)
2. **Write long prompts to files** — command-line escaping is fragile
3. **Use tmux for anything that might outlast the session** — kimi tasks can run for minutes
4. **Read results, don't watch them** — dispatch, continue working, check later
5. **The 80/20 rule**: 80% of what you ask Claude to do could be done by Kimi. The 20% that can't is where Claude's value actually lives

## Limitations

- Kimi CLI needs WSL (Windows) or native Linux/macOS
- No direct inter-agent communication — results pass through files or stdout
- Kimi's context is separate from Claude's — you need to summarize what you want, not reference "the conversation above"
- tmux sessions don't survive WSL restarts
- Claude Code's sandbox may restrict some WSL operations — ensure `wsl` is in the permissions allowlist
