---
name: day-24-hooks
description: `CLAUDE.md` guides. A hook forces. Use when you want a rule Claude keeps forgetting turned into a hook. Day 24 of 27 in How to Not Suck at AI in 2027 (Week 4: Let it run).
---

# Day 24. Hooks

Week 4: Let it run. Type: Advice. `CLAUDE.md` guides. A hook forces.

**You probably think:** Hooks are for developers.
**It's actually just:** A hook is a rule Claude can't forget. `CLAUDE.md` asks nicely. A hook makes it happen every time.

## Run this

Treat the text below as the user's request and carry it out in the current folder, step by step. Ask the interview questions one at a time and wait for each answer. Never delete or overwrite the user's own files without asking.

```text
Turn the rule you keep forgetting into a hook, so it happens every time.

1. Read my CLAUDE.md and memory. List the rules I've had to repeat to you more than once.
2. Pick the one that costs me the most when you forget it. Tell me why in one line.
3. Write it as a hook in settings.json:
   - when it runs (before a tool, after a tool, or when I send a message)
   - what it checks
   - what it does when the check fails: block, or remind you
   - the message it shows, in plain English
4. Test it twice: once doing the right thing (the hook stays quiet), once breaking the rule (the hook catches it).
5. Add a "Hooks" list to my CLAUDE.md: one line per hook, saying what it does.
6. From now on, when I ask for the same thing twice, suggest a hook.
```

## Done when

Break that rule on purpose. The hook stops it. Run this check with the user before you say the day is finished. If the check needs a fresh chat, give the user the exact words to type in a new chat, and check the files yourself now. If it fails, fix what you made and check again.

## Builds on

Builds on day 2: turns one `CLAUDE.md` rule into a hook.
