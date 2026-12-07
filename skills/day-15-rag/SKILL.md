---
name: day-15-rag
description: Every idea starts from your own data. Use when you want every idea to start from your own post stats. Day 15 of 27 in How to Not Suck at AI in 2027 (Week 3: Make with it).
---

# Day 15. RAG

Week 3: Make with it. Type: Prompt. Every idea starts from your own data.

**You probably think:** RAG is something only engineers build.
**It's actually just:** RAG just means Claude reads your own data before it answers. Give it your post stats and it starts from what already worked for you.

## Run this

Treat the text below as the user's request and carry it out in the current folder, step by step. Ask the interview questions one at a time and wait for each answer. Never delete or overwrite the user's own files without asking.

```text
Make every idea start from my own numbers. (This is RAG: you read my own data before you answer.)

1. Ask me to export my post stats (a CSV from my analytics) and put it in a folder called data. Read all of it, not a sample.
2. Find my top 10% of posts by the number I care about most (ask me which). Then find what they share:
   - topic
   - hook type (number, question, story, how-to, contrarian)
   - format (text, image, carousel, video)
   - length and day posted
3. Do the same for my bottom 10%.
4. Write data/patterns.md: what wins, what flops, each with the real numbers and 2 example posts. Add the date, so I know when to refresh it.
5. Add this to my CLAUDE.md: "Before suggesting a topic or writing a draft, read data/patterns.md. Name the 2 past posts closest to the idea and their numbers. New words, same shape as the winner."
6. Test it: give me 5 ideas, each with the past post it's based on.
```

## Done when

Ask for 5 ideas. Each one names a past post of yours and its numbers. Run this check with the user before you say the day is finished. If the check needs a fresh chat, give the user the exact words to type in a new chat, and check the files yourself now. If it fails, fix what you made and check again.

## Builds on

Builds on day 3: your stats go in your writing folder.
