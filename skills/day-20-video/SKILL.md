---
name: day-20-video
description: A skill that turns any page into a video. Use when you want to turn a page into a finished video file. Day 20 of 27 in How to Not Suck at AI in 2027 (Week 3: Make with it).
---

# Day 20. Video

Week 3: Make with it. Type: Skill. A skill that turns any page into a video.

**You probably think:** Video needs an editor and expensive software.
**It's actually just:** Claude can turn a web page into a finished video file.

## Before you start (the user does this)

Show the user these steps word for word. Wait until they say they are done. Claude cannot run these itself.

```text
/plugin marketplace add heygen-com/hyperframes
/plugin install hyperframes@hyperframes
```

## Run this

Treat the text below as the user's request and carry it out in the current folder, step by step. Ask the interview questions one at a time and wait for each answer. Never delete or overwrite the user's own files without asking.

```text
Make a 10-second video of my best stat, using the hyperframes skill I just installed. Save the MP4 in this folder and tell me where it is.
```

## Done when

Ask for a 10-second video of your best stat. You get an MP4 file. Run this check with the user before you say the day is finished. If the check needs a fresh chat, give the user the exact words to type in a new chat, and check the files yourself now. If it fails, fix what you made and check again.

## Builds on

Builds on day 11: turn one of your artifacts into a 10-second video.
