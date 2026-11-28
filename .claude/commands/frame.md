---
description: Frame a problem on one page (problem, target user, riskiest assumption, success signal)
argument-hint: <problem statement in a sentence or two>
---

Frame this problem on a single page so the team can prototype it this afternoon.

Problem as given: $ARGUMENTS

If the problem statement above is empty, ask for one and stop.

## Steps

1. Pick a short slug for the problem (lowercase words joined with hyphens, three or four words at most). Get today's date with `date +%F`. Create the folder `work/<date>-<slug>/`.
2. If anything essential is missing (who has this problem, what they do today), ask at most three short questions before writing. Otherwise make reasonable assumptions and list them.
3. Write `work/<date>-<slug>/frame.md` using the template below. Keep it to one page.
4. Reply with the file path, the riskiest assumption in one sentence, and the next command to run: `/prototype <slug>`.

## How to pick the riskiest assumption

List every assumption the idea depends on. For each one, ask two questions: how bad is it if we're wrong, and how little do we actually know. The riskiest assumption scores high on both. It must be something a participant's behaviour in a clickable prototype can confirm or kill. "People want this" is too vague. "Approvers will act on a request from the notification alone, without opening the full report" is testable.

## Template

```markdown
# Frame: <problem name>

Date: <date>
Owner: <name or TODO>

## Problem

<Two or three sentences. Who is stuck, on what, and what it costs them today. Use a number if you have one.>

## Target user

<One specific person type. Their job, the moment they hit this problem, and what they do today instead.>

## What we believe

<Bulleted list of the assumptions the idea rests on.>

## Riskiest assumption

<One sentence. The assumption that sinks the idea if it's false and that we know least about.>

Why this one: <one or two sentences>

## Success signal

<What participants must do in the prototype for us to keep going. Observable behaviour with a threshold, for example "4 of 5 approvers complete an approval in under 30 seconds without opening the receipt".>

Kill signal: <the behaviour that would make us stop or pivot>

## Out of scope for this test

<What we are deliberately not testing today.>

## Assumptions made while framing

<Anything Claude assumed because the input didn't say.>
```
