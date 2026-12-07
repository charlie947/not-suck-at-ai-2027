---
name: day-03-folders
description: One folder per job, each with its own rules. Use when you want one folder per job, each with its own rules. Day 3 of 27 in How to Not Suck at AI in 2027 (Week 1: Set it up).
---

# Day 3. Folders

Week 1: Set it up. Type: Advice. One folder per job, each with its own rules.

**You probably think:** Sorting files is admin.
**It's actually just:** A folder is how Claude knows which job it's doing. One folder per job keeps each job's rules apart.

## Run this

Treat the text below as the user's request and carry it out in the current folder, step by step. Ask the interview questions one at a time and wait for each answer. Never delete or overwrite the user's own files without asking.

```text
Set up my folders so you always know which job you're doing.

1. Interview me, one question at a time (6 at most): the jobs I do every week, which ones repeat, which tools each one uses, and where the finished work goes.
2. Make one folder per job inside this folder. Keep names short and plain (newsletter, linkedin, clients). Add one more called writing, with my best posts and newsletters in it.
3. In each job folder, make:
   - a CLAUDE.md with: what this job is, who it's for, what good looks like, the steps I follow, and the checks before it's done
   - a references folder for examples I like
   - an outputs folder for finished work, one subfolder per piece
4. In my CLAUDE.md from day 2, fill in the "Where things live" table: "When the job is X, work in folder Y and read its CLAUDE.md first."
5. Keep each folder's CLAUDE.md under 50 lines. Anything longer goes in its own file, with a pointer.
6. Show me the folder tree when you're done.
```

## Done when

Open a job folder and ask "What is this folder for?" It answers from that folder's own file. Run this check with the user before you say the day is finished. If the check needs a fresh chat, give the user the exact words to type in a new chat, and check the files yourself now. If it fails, fix what you made and check again.

## Builds on

Builds on day 2: fills in the table in your `CLAUDE.md`.
