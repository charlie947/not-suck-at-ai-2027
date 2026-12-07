---
name: day-12-usage
description: See your limits live. Big model only for big jobs. Use when you want to see your usage live and save the big model for big jobs. Day 12 of 27 in How to Not Suck at AI in 2027 (Week 2: Teach it).
---

# Day 12. Usage

Week 2: Teach it. Type: Skill. See your limits live. Big model only for big jobs.

**You probably think:** You need the biggest model for everything, so you hit your limit by Wednesday.
**It's actually just:** Most work runs fine on the everyday model. The big one is for big thinking, and it burns your limit fast.

## Before you start (the user does this)

Show the user these steps word for word. Wait until they say they are done. Claude cannot run these itself.

```text
/plugin marketplace add jarrodwatts/claude-hud
/plugin install claude-hud
/reload-plugins
/hud
```

## Run this

Treat the text below as the user's request and carry it out in the current folder, step by step. Ask the interview questions one at a time and wait for each answer. Never delete or overwrite the user's own files without asking.

```text
Look at how I used you this week. List my last 20 jobs and sort them into two groups:
- Thinking jobs: strategy, analysis, judging quality, a big build.
- Doing jobs: drafting, formatting, renaming, small fixes, research I will check anyway.

Then add a "Which model" section to my CLAUDE.md:
1. Use Sonnet for doing jobs. Use Opus only for thinking jobs, and tell me in one line when you switch.
2. Before a long job, tell me roughly how much of my limit it will use.
3. When my context is over half full, say so and suggest what to drop.

Show me the two lists, so I can move any job you put in the wrong group.
```

## Done when

Your usage and context show under every chat, so you see the limit coming before you hit it. Run this check with the user before you say the day is finished. If the check needs a fresh chat, give the user the exact words to type in a new chat, and check the files yourself now. If it fails, fix what you made and check again.
