---
name: day-16-rubric
description: Score every draft out of 100 against your winners. Use when you want every draft scored out of 100 against your best posts. Day 16 of 27 in How to Not Suck at AI in 2027 (Week 3: Make with it).
---

# Day 16. Rubric

Week 3: Make with it. Type: Prompt. Score every draft out of 100 against your winners.

**You probably think:** You're the only one who can judge good.
**It's actually just:** Write down what your best posts do, and Claude can score every draft against it before you see it.

## Run this

Treat the text below as the user's request and carry it out in the current folder, step by step. Ask the interview questions one at a time and wait for each answer. Never delete or overwrite the user's own files without asking.

```text
Build my rubric from my own numbers, not from writing advice.

1. Read my post stats. Pick my 10 best and 10 worst by the number I care about most (say which: likes, comments, shares or sign-ups).
2. Read both sets side by side. Find 5 things my best posts do that my worst don't. Each one must be something a stranger could check with a yes or a no.
3. Turn them into rubric.md: 5 categories, 100 points in total. Weight each one by how strongly it separates best from worst. Under each category, quote one best post that does it and one worst post that doesn't.
4. Set the pass mark at 85.
5. Score my last 5 posts against it. If the scores don't match how they actually did, the rubric is wrong. Fix it and score again.
6. Then add this to my CLAUDE.md: "Score every draft against rubric.md before you show me. List every point you took off, with the line that lost it."
```

## Done when

Ask for a draft. It arrives with a score and the points it lost. Run this check with the user before you say the day is finished. If the check needs a fresh chat, give the user the exact words to type in a new chat, and check the files yourself now. If it fails, fix what you made and check again.

## Builds on

Builds on day 15: it runs on the stats you exported.
