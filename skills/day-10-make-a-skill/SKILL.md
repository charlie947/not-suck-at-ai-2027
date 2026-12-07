---
name: day-10-make-a-skill
description: Typed it twice? Make it a skill, or record it once. Use when you want to turn a job you have done more than twice into a skill. Day 10 of 27 in How to Not Suck at AI in 2027 (Week 2: Teach it).
---

# Day 10. Skills

Week 2: Teach it. Type: Skill. Typed it twice? Make it a skill, or record it once.

**You probably think:** A skill is code you have to write.
**It's actually just:** A skill is a saved set of instructions with a name. Anything you've typed twice can be one.

## Run this

Treat the text below as the user's request and carry it out in the current folder, step by step. Ask the interview questions one at a time and wait for each answer. Never delete or overwrite the user's own files without asking.

```text
Turn a job I do often into a skill.

1. Ask me which job I've done more than twice this month. If I'm not sure, look at this chat and my folders and suggest three.
2. Interview me about that job, one question at a time (6 at most): what starts it, the steps in order, what good looks like, what usually goes wrong, and what I check before it's done.
3. Write the skill at skills/<name>/SKILL.md with:
   - name and a one-line "Use when..." description with the exact words I'd type to start it
   - Steps, numbered, one action each
   - Checks before it's done
   - Traps: the mistakes we've already made, and the fix for each
   - One worked example from a real job
4. Keep it under 100 lines. Put long examples or reference lists in their own files next to it.
5. Run it once on a real job. Tell me where it was unclear, then fix the skill.

No terminal? In Cowork, press record, do the job once while you talk it through, then ask Claude to turn the recording into a skill with the same sections.
```

## Done when

Close Claude, open it again and type /. Your new skill is in the list. Run this check with the user before you say the day is finished. If the check needs a fresh chat, give the user the exact words to type in a new chat, and check the files yourself now. If it fails, fix what you made and check again.

## Builds on

Builds on day 9: your morning brief becomes your first skill.
