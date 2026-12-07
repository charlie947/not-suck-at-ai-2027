---
name: day-02-claude-md
description: Your front desk, not your filing cabinet. Use when you want Claude to know who you are and how you like answers in every chat. Day 2 of 27 in How to Not Suck at AI in 2027 (Week 1: Set it up).
---

# Day 2. CLAUDE.md

Week 1: Set it up. Type: File. Your front desk, not your filing cabinet.

**You probably think:** A complicated settings file.
**It's actually just:** A text note Claude reads before every chat: who you are, how you like answers, what to check. Like custom instructions, but in a file.

## Run this

Treat the text below as the user's request and carry it out in the current folder, step by step. Ask the interview questions one at a time and wait for each answer. Never delete or overwrite the user's own files without asking.

```text
Build my CLAUDE.md, the note you read before every chat. Treat it as a front desk, not a filing cabinet.

1. Look at every folder and file in this folder. List what each one is for in one line.
2. Interview me, one question at a time (8 at most): who I am, what I do, who I make things for, how I like answers (length, format, tone), words I never use, and what you must check before you tell me something is done.
3. Write CLAUDE.md with these sections, in this order:
   - Who I am (3 lines)
   - How I like answers (5 rules)
   - Never (the words and habits I banned)
   - Where things live: a table of "when the job is X, read file Y first"
   - Before you say it's done (the checks)
4. Keep anything longer than a few lines in its own file, and point to it from the table.
5. Keep the whole file under 200 lines (Anthropic's own guidance). Show me the line count.
6. Start a fresh chat and ask "Who am I and how do I like answers?" If the answer is wrong, fix the file.
```

## Done when

Start a new chat and ask "Who am I?" It knows without you telling it. Run this check with the user before you say the day is finished. If the check needs a fresh chat, give the user the exact words to type in a new chat, and check the files yourself now. If it fails, fix what you made and check again.

## Builds on

Builds on day 1: starts from the `about-me.md` file you made.
