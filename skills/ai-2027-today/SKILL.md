---
name: ai-2027-today
description: Runs today's step of How to Not Suck at AI in 2027. Use when the user says "today's step", "what's today", "next day" or "continue the course", or asks which of the 27 days to do next.
---

# How to Not Suck at AI in 2027: today's step

27 days, one a day from 05/12 to 31/12. Each day is its own skill, named `day-NN-<topic>`.

## Steps

1. Read `ai-2027-progress.md` in the current folder. If it does not exist, create it with one line: `# Days done`.
2. Work out the calendar day: Day = today's date in December minus 4. Before 05/12 it is Day 1. After 31/12 there is no calendar day.
3. Work out the next day: the lowest day number not yet listed as done in `ai-2027-progress.md`.
4. Tell the user in two lines: the next day to do (number and topic) and where the calendar is. If they are behind, say how many days, and offer to do the next one now. Never skip a day unless the user asks: each day builds on the ones before it.
5. Run the skill for that day (`day-NN-<topic>`), including its "Done when" check.
6. When the check passes, add a line to `ai-2027-progress.md`: `- Day N, <topic>, done DD/MM/YYYY`.

## The 27 days

Week 1, Set it up: 1 claude-code · 2 claude-md · 3 folders · 4 memory · 5 icp · 6 voice · 7 story-bank
Week 2, Teach it: 8 ban-list · 9 morning-brief · 10 make-a-skill · 11 artifacts · 12 usage · 13 compaction · 14 prd
Week 3, Make with it: 15 rag · 16 rubric · 17 references · 18 design · 19 research · 20 video · 21 second-opinion
Week 4, Let it run: 22 agent-team · 23 automation · 24 hooks · 25 harness · 26 github · 27 clean-claude-md
