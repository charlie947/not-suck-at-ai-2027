---
name: day-21-second-opinion
description: Plug in Gemini and Codex for a second opinion. Use when you want Gemini and Codex as a second opinion on big decisions. Day 21 of 27 in How to Not Suck at AI in 2027 (Week 3: Make with it).
---

# Day 21. Other models

Week 3: Make with it. Type: Step. Plug in Gemini and Codex for a second opinion.

**You probably think:** You have to pick one AI and stick with it.
**It's actually just:** You can ask Gemini and Codex from inside Claude and compare the answers.

## Before you start (the user does this)

Show the user these steps word for word. Wait until they say they are done. Claude cannot run these itself.

```text
Install both in your terminal (free accounts work):
npm install -g @openai/codex
npm install -g @google/gemini-cli
```

## Run this

Treat the text below as the user's request and carry it out in the current folder, step by step. Ask the interview questions one at a time and wait for each answer. Never delete or overwrite the user's own files without asking.

```text
Add a "Second opinion" section to my CLAUDE.md:
1. For a big decision (a strategy, a new build, a change to my whole setup), ask Codex (codex exec) and Gemini (gemini -p) the same question, with the same files.
2. Don't show me three answers. Show me one page:
   - where all three of you agree
   - where you disagree, and the strongest case for each side
   - your pick, and what would change your mind
3. For checking work, ask the other model to find mistakes, not to rewrite it.
4. I make the final call.

Test it now on one real decision I'm stuck on. Ask me what it is.
```

## Done when

Ask a big question. You get one page: where the models agree, where they disagree, and a pick. Run this check with the user before you say the day is finished. If the check needs a fresh chat, give the user the exact words to type in a new chat, and check the files yourself now. If it fails, fix what you made and check again.

## Builds on

Builds on day 2: adds a Second opinion section to your `CLAUDE.md`.
