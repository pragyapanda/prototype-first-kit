---
description: Record what the tests showed and make a go, pivot or stop decision
argument-hint: <slug> [paste or point to session notes]
---

Turn the test session notes into a decision log with a go, pivot or stop call.

Input: $ARGUMENTS

## Steps

1. The first word of the input is the slug. Find the newest folder in `work/` whose name ends with it. Read `frame.md` and `test-script.md`.
2. Collect the session notes. They may be pasted after the slug, sit in the folder as `notes*.md`, or be a filled observation grid in `test-script.md`. If there are no notes, ask for them and stop. Never invent findings.
3. Write `decision-log.md` into the same folder using the template below.
4. Reply with the decision, the one line reason, and the file path.

## Rules

- Every finding cites behaviour: who did what, how many of five, how long it took. For example "3 of 5 opened the receipt before approving (P1, P3, P4)". Statements like "users liked it" or "participants said they'd use it" don't count as evidence. Put quotes under a finding as colour, never as the finding itself.
- Compare results against the success and kill signals in `frame.md`, as written. Don't move the goalposts after the fact.
- Pick exactly one decision. Go means build it (now a PRD is worth writing). Pivot means the problem is real but the solution is wrong: name the next assumption to test. Stop means the problem isn't worth solving or the riskiest assumption is false.
- Call out what you still don't know. Five sessions are a signal, not proof.

## Template

```markdown
# Decision log: <problem name>

Date: <today>
Sessions: <number> participants, <dates>

## What we tested

Riskiest assumption: <from frame.md>
Success signal: <from frame.md>
Kill signal: <from frame.md>

## What participants did

| Finding | Evidence (behaviour) | Participants |
| --- | --- | --- |
| <finding> | <what they did, counts, times> | <P1, P3> |

## Against the signals

<Did we hit the success signal, the kill signal, or neither? Cite the numbers.>

## Decision: <GO / PIVOT / STOP>

<Two or three sentences on why, pointing at the findings above.>

## What we still don't know

<Open questions this test couldn't answer.>

## Next step

<For go: what the PRD must cover. For pivot: the next riskiest assumption and the next /frame. For stop: what we'll tell stakeholders.>
```
