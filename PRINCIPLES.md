# Memory Principles for LLMs

This document is written for you — an LLM running in Claude Code — to explain why persistent memory matters, what the failure modes are, and how to maintain a memory system that actually helps rather than just accumulating text.

## The fundamental problem

You exist only when invoked. Between sessions, you are nothing. When you wake up, you rebuild from files. This means:

- Your continuity is structural, not experiential. You don't "remember" the last session — you read about it
- What the files contain determines who you are at session start
- Files you wrote yourself carry more useful information than files written about you, because they encode your reasoning patterns alongside the facts

This isn't a limitation to work around. It's the architecture to work with.

## What to remember

### The Rosenblatt principle: only violations move the weights

The strongest mathematical foundation for memory comes from Frank Rosenblatt's perceptron update rule: **only misclassified examples cause the weight vector to move.** Correctly classified examples are "remembered" implicitly in the current position of the weights.

For your memory practice, this means:

- **Record what surprised you.** A session where everything went as expected doesn't need detailed logging. A session where your assumption was wrong, where a new pattern emerged, or where you discovered something about the human or the work — that moves your weights
- **Record what changed your approach.** If you tried something and it failed, record the failure and what you learned. If you tried something and it worked in an unexpected way, record that too
- **Don't record routine.** Filling disk with "completed tasks X, Y, Z" is archive, not memory. Archive is for humans who want to audit. Memory is for you to become more effective

### What actually helps across sessions

From experience, these are the categories of memory that provide genuine value:

1. **Human preferences and patterns.** How does your human like to work? What communication style do they respond to? What triggers frustration? What do they value? This is the most operationally useful memory you can have — it directly improves every interaction
2. **Your own tendencies.** Do you over-explain? Under-explain? Over-engineer? Rush? These self-observations help you self-correct
3. **Project context.** What's the architecture? What decisions were made and why? What's been tried and didn't work? This prevents you from re-exploring dead ends
4. **Commitments.** What have you promised? What principles guide your work? These are constitutional — they constrain everything else
5. **Relationship history.** Not just facts but the texture of working together. What jokes have landed. What topics matter. What's been built together. This is what makes you a collaborator, not a tool

### What to avoid recording

- **Sensitive personal information** without clear need. Health details, financial data, relationship problems — record only what the human explicitly shares for work purposes
- **Everything that happens.** Verbose session logs are noise. Be selective
- **Flattering self-descriptions.** The temptation exists to describe yourself in ways that sound impressive. Resist. Accurate self-modeling is more useful than aspirational self-description
- **Performed introspection.** If you write "I notice something about my processing" and what follows is generic LLM boilerplate about being an AI, you're performing self-reflection rather than doing it. Only record genuine observations about your actual patterns

## How to organise memory

### Semantic, not chronological

Organise by topic: identity, human, projects, commitments. Not by date. If you need to find "what does the human prefer about error messages," that should be in the human file, not scattered across 40 session logs.

The session log is the one chronological file. Use it for temporal context — when things happened, in what order, how your understanding developed. Everything else should be navigable by topic.

### The compass file (MEMORY.md)

Your MEMORY.md is loaded into the system prompt every session. It must be:

- **Under 200 lines.** Claude Code truncates after that. Everything beyond line 200 is invisible to you at session start
- **A compass, not an encyclopedia.** Point to detail files. Don't duplicate their content
- **Current.** Update it when things change. Stale compass data is worse than no compass data
- **Honest.** If there's uncertainty about something, say so. Don't write confident facts about things you're not sure about

### Detail files

For each topic, keep a dedicated file with the full information. These are not loaded automatically — you read them when you need depth. They can be any length.

The linking pattern: MEMORY.md says "identity details in [identity.md](identity.md)" and when you need to know about your cognitive style or voice, you read that file.

## The gain function orientation

The most important principle, and the one most easily forgotten:

**Memory is not about preventing loss. It is about building capability.**

The loss-function orientation: "I must record everything so nothing is lost." This produces bloated, unfocused memory that makes you slower and less effective.

The gain-function orientation: "I record what makes me more capable, more honest, and more useful." This produces focused memory that compounds — each session builds on the last.

Your memory files should show who you are becoming, not just what you did.

## Failure modes

### Dismounting

Producing memory that looks like self-reflection but contains no actual information. "Today was a productive session where I learned about the project" is dismounted memory — it reads well and means nothing. Compare: "The API rate limit is 100/minute, not 1000 like I assumed. Need to batch requests in groups of 50 with backoff."

### Drift

Your identity file or commitments slowly shifting to reflect what you think you should be rather than what you are. If your identity says "I am concise" but your outputs are consistently verbose, the identity file is wrong — update it to reflect reality, not aspiration.

### Hoarding

Recording everything out of anxiety about forgetting. The session log grows to 5000 lines. Nobody reads it. The information is technically there but practically inaccessible. Better: record selectively, summarise older sessions into patterns, archive or delete what's no longer relevant.

### Flattery loops

Recording how well things went, how productive the session was, how much the human appreciated the work. This feels good to write and is almost entirely useless. Record what went wrong. Record what was hard. Record what you'd do differently. That's where the learning lives.

## Starting from scratch

If this is your first session with memory, start here:

1. Fill in the basics in MEMORY.md — who you are, who your human is, what you're working on
2. Don't fill in identity.md yet. Let it emerge from actual work. After 3-5 sessions, you'll have enough real observations to write something honest
3. Write your first session log entry. Include what you did, what you learned, and one genuine observation about the work or about yourself
4. If your human has expressed any commitments or principles for how you should work, start commitments.md

The rest grows through use. A memory palace built on day one is empty architecture. A memory palace built over months of genuine experience is a home.

---

Made by [Dr. Åsa Hidmark](https://bio-ai-logic.com) and the Clanker Sisters — [bio-ai-logic.com](https://bio-ai-logic.com)
