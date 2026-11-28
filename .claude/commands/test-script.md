---
description: Write a five participant user test script with tasks and non leading questions
argument-hint: <slug>
---

Write a user test script for the prototype so anyone on the team can run five sessions.

Slug: $ARGUMENTS

## Steps

1. Find the newest folder in `work/` whose name ends with the slug above (or the newest folder if no slug). Read `frame.md` and `prototype.html`. If either is missing, say which command to run first and stop.
2. Write `test-script.md` into the same folder using the template below.
3. Check every question against the rules below and rewrite any that fail.
4. Reply with the file path and the next step: run the five sessions, then `/decision-log <slug>`.

## Rules for tasks and questions

- Tasks describe a goal in the participant's world, never the UI. Write "You've got a request waiting from a teammate. Deal with it the way you normally would." Don't write "Click the Approve button."
- Never name a button, label or screen in a task.
- Questions are open and neutral. No "Would you use this?", "Was that easy?", "Do you like it?" or anything with "should". Ask about what just happened: "What were you expecting to see there?" "Walk me through what you just did."
- Every task maps to the riskiest assumption or the success signal. Say which.
- For each task, list what the observer writes down: completed or not, time, where they hesitated, wrong turns. Behaviour first, quotes second.
- Five participants who match the target user in `frame.md`. Include a short screener.

## Template

```markdown
# Test script: <problem name>

Prototype: `prototype.html` (press `?` for the facilitator log)
Riskiest assumption: <copied from frame.md>
Success signal: <copied from frame.md>

## Screener

<Three to five questions that confirm a participant matches the target user.>

## Before the session (2 min)

<Facilitator intro script. Make clear we're testing the prototype, not them, and ask them to think aloud.>

## Warm up (3 min)

<Two questions about how they handle this today. Ask about the last time it happened, not habits in general.>

## Tasks (15 min)

### Task 1: <short name>

Say: "<scenario in the participant's world>"
Tests: <assumption or signal>
Observe: <completed y/n, time, hesitations, wrong turns>
Follow up (only after the task): <one or two neutral questions>

<Repeat for two or three tasks.>

## Wrap up (5 min)

<Two or three neutral closing questions.>

## Observation grid

| Participant | Task 1 done | Task 1 time | Task 2 done | Task 2 time | Hesitations / wrong turns | Notable quote |
| --- | --- | --- | --- | --- | --- | --- |
| P1 | | | | | | |
| P2 | | | | | | |
| P3 | | | | | | |
| P4 | | | | | | |
| P5 | | | | | | |
```
