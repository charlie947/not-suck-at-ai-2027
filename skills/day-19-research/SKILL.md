---
name: day-19-research
description: Ask a big question, get an answer with sources. Use when you want research answers with a source linked to every claim. Day 19 of 27 in How to Not Suck at AI in 2027 (Week 3: Make with it).
---

# Day 19. Research

Week 3: Make with it. Type: Prompt. Ask a big question, get an answer with sources.

**You probably think:** AI makes things up, so you can't trust it for research.
**It's actually just:** Claude can search the web, read the sources and link every claim.

## Run this

Treat the text below as the user's request and carry it out in the current folder, step by step. Ask the interview questions one at a time and wait for each answer. Never delete or overwrite the user's own files without asking.

```text
Add a "Research" section to my CLAUDE.md:
1. When I ask a research question, search the web first. Never answer from memory alone.
2. Read at least 5 sources. Prefer the original: the company's own page, the study, the official docs.
3. Give me one page: the answer in 3 lines, then the evidence, with a link after every claim.
4. Say how sure you are, and name anything you could not confirm.
5. Put a date on every fact. Flag anything older than 12 months.
6. Save the page as research/<topic>.md so I can find it later.

Test it now on one real question I need answered for work. Ask me what it is.
```

## Done when

Ask one real question. You get a one-page answer, every claim has a link, and the file is saved in research/. Run this check with the user before you say the day is finished. If the check needs a fresh chat, give the user the exact words to type in a new chat, and check the files yourself now. If it fails, fix what you made and check again.

## Builds on

Builds on day 2: adds a Research section to your `CLAUDE.md`.
