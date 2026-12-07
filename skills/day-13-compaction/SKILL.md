---
name: day-13-compaction
description: Tell it what to keep when the chat gets long. Use when you want Claude to keep the thread when a long chat gets compacted. Day 13 of 27 in How to Not Suck at AI in 2027 (Week 2: Teach it).
---

# Day 13. Compaction

Week 2: Teach it. Type: Prompt. Tell it what to keep when the chat gets long.

**You probably think:** Long chats make Claude forget, so you start again.
**It's actually just:** When a chat gets long, Claude squeezes it down. You get to decide what it keeps.

## Run this

Treat the text below as the user's request and carry it out in the current folder, step by step. Ask the interview questions one at a time and wait for each answer. Never delete or overwrite the user's own files without asking.

```text
Make sure you never lose the thread in a long chat.

1. Add a "Compact instructions" section to my CLAUDE.md:
   "When you compact, keep: the current task, the decisions we made (in my words), every file path and link I gave you, and what's left to do. Drop: tool output, and anything from a task we already finished."
2. Add a "Long jobs" rule: "On any job with more than 3 steps, keep a file called PROGRESS.md in the project folder. After each step, update it with: what's done, what's next, decisions made and the exact paths. After a compaction, read it first."
3. Add: "Never ask me to start a new chat. Finish the job here."
4. Test it now: write PROGRESS.md for the job we're on, then tell me what you'd keep if you compacted right now.
```

## Done when

After a long chat, ask "What are we doing and what did we decide?" It still knows. Run this check with the user before you say the day is finished. If the check needs a fresh chat, give the user the exact words to type in a new chat, and check the files yourself now. If it fails, fix what you made and check again.

## Builds on

Builds on day 2: the keep list goes in your `CLAUDE.md`.
