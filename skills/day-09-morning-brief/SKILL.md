---
name: day-09-morning-brief
description: Plugs Claude into your inbox and calendar. Use when you want a morning brief from your inbox and calendar. Day 9 of 27 in How to Not Suck at AI in 2027 (Week 2: Teach it).
---

# Day 9. MCP

Week 2: Teach it. Type: Prompt. Plugs Claude into your inbox and calendar.

**You probably think:** MCP is a developer protocol you need code for.
**It's actually just:** MCP is just the plug that lets Claude use your other apps. In the app they're called connectors: a few clicks and it can read your inbox and calendar.

## Before you start (the user does this)

Show the user these steps word for word. Wait until they say they are done. Claude cannot run these itself.

```text
First, in the Claude app go to Settings, then Connectors, and connect Gmail, Google Calendar and Notion (or wherever your notes live). These connectors run on MCP, the plug that lets Claude use your other apps.
```

## Run this

Treat the text below as the user's request and carry it out in the current folder, step by step. Ask the interview questions one at a time and wait for each answer. Never delete or overwrite the user's own files without asking.

```text
Build me a morning brief.

1. Ask me, one question at a time (5 at most): my 3 priorities this month, the people whose emails always matter, and what I never want flagged (newsletters, receipts, notifications).
2. Save my answers in brief/priorities.md. I'll update it each month.
3. When I type "brief":
   - Read today's calendar. For each meeting, say who it's with and the one thing I need to know going in.
   - Read the last 24 hours of email. Skip newsletters, receipts and anything automated. Find who's waiting on me, and how long they've been waiting.
   - Check both against priorities.md.
4. Give me one short page:
   - The 3 things that matter today, each linked to a real email or meeting
   - Who's waiting on a reply, oldest first
   - One thing I can safely ignore
5. Never send or archive anything. Only read and report.
6. Save the steps in brief/BRIEF.md so typing "brief" runs it. Show me today's brief as the first test.
```

## Done when

Type "brief". You get 3 lines, each one naming a real email or meeting. Run this check with the user before you say the day is finished. If the check needs a fresh chat, give the user the exact words to type in a new chat, and check the files yourself now. If it fails, fix what you made and check again.
