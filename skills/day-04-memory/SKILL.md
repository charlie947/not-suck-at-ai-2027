---
name: day-04-memory
description: A folder of lessons it reads every session. Use when you want Claude to stop repeating mistakes you have corrected. Day 4 of 27 in How to Not Suck at AI in 2027 (Week 1: Set it up).
---

# Day 4. Memory

Week 1: Set it up. Type: File. A folder of lessons it reads every session.

**You probably think:** Claude remembers everything on its own.
**It's actually just:** It forgets between chats unless it has somewhere to write things down. A memory folder is a list of lessons it reads every time.

## Run this

Treat the text below as the user's request and carry it out in the current folder, step by step. Ask the interview questions one at a time and wait for each answer. Never delete or overwrite the user's own files without asking.

```text
Build my memory, so you stop making the same mistake twice.

1. Make a folder called memory, with a file called INDEX.md inside it.
2. Every memory is its own short file with:
   - a name (short, with dashes)
   - a one-line description, so you know when it matters
   - a type: me (who I am), feedback (how I want you to work), project (what's going on) or reference (where things live)
   - the fact itself
   - for feedback: "Why:" (what went wrong) and "How to apply:" (what to do next time)
3. Add one line per memory to INDEX.md: the name and a few words on when to use it.
4. Rules:
   - When I correct you, save it as feedback in the same turn. Don't ask.
   - Before saving, check whether a memory already covers it. Update that one, don't add a twin.
   - Delete a memory the moment it's proved wrong.
   - Never save what's already in my files or CLAUDE.md.
   - Keep INDEX.md under 150 lines. When it gets close, merge or delete.
5. Go back through this chat and save anything I've corrected so far.
6. Add this to my CLAUDE.md: "Read memory/INDEX.md at the start of every session. Open a memory file before acting on it."
```

## Done when

Correct it once. Next session, it does not make that mistake again. Run this check with the user before you say the day is finished. If the check needs a fresh chat, give the user the exact words to type in a new chat, and check the files yourself now. If it fails, fix what you made and check again.

## Builds on

Builds on day 2: adds one line to your `CLAUDE.md`.
