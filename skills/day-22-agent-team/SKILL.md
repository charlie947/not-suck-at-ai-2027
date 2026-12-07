---
name: day-22-agent-team
description: A team of helpers, one job each, plus a quality check. Use when you want a team of agents, one job each, with a quality check at the end. Day 22 of 27 in How to Not Suck at AI in 2027 (Week 4: Let it run).
---

# Day 22. Agents

Week 4: Let it run. Type: Prompt. A team of helpers, one job each, plus a quality check.

**You probably think:** A robot that runs your business on its own.
**It's actually just:** An agent is just Claude with one job, its own instructions and the tools for that job. A team is a few of those, passing work down the line.

## Run this

Treat the text below as the user's request and carry it out in the current folder, step by step. Ask the interview questions one at a time and wait for each answer. Never delete or overwrite the user's own files without asking.

```text
Build me an agent team for one process I do every week.

1. Ask me which process. Then interview me, one question at a time (6 at most): the steps, what each step needs, what good output looks like and where it usually goes wrong.
2. Split it into 3 to 5 specialists, one job each (for example: researcher, writer, checker). Write one file per specialist in an agents folder with:
   - its one job
   - what it reads before it starts (my CLAUDE.md, ICP, voice, rubric)
   - what it hands to the next agent, and in what shape
   - what it must never do
3. Use Opus for agents that judge or analyse, and Sonnet for ones that do.
4. The last agent is a quality checker. It scores the output out of 100 against my rubric and sends it back with the exact fixes if it scores under 95.
5. Write the hand-off order in agents/TEAM.md.
6. Run the team once on a real job. Show me what each agent did, and fix the weakest one.
```

## Done when

Hand it the job and walk away. You come back to a finished, scored output. Run this check with the user before you say the day is finished. If the check needs a fresh chat, give the user the exact words to type in a new chat, and check the files yourself now. If it fails, fix what you made and check again.

## Builds on

Builds on days 10 and 16: each helper is one of your skills, with your rubric as the last check.
