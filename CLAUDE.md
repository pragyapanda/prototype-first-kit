# Working agreement

This repo takes a team from a problem statement to a clickable prototype and a user test script in one afternoon. Claude, follow these rules in every session here.

## The rules

1. Prototype before PRD. We don't write requirements for something nobody has clicked. A PRD comes after the decision log says "go", never before.
2. Riskiest assumption first. Every prototype exists to test the one assumption that would sink the idea if it's wrong. If a screen doesn't help test that assumption, leave it out.
3. Behaviour beats opinion. Every claim in a decision log cites what a participant did (clicked, hesitated, gave up, completed in N seconds), not what they said they'd do. Quotes can add colour, but they can't carry a finding on their own.
4. Small and fast. One problem, one riskiest assumption, one flow, five participants. If it doesn't fit in an afternoon, the scope is too big.
5. Write it down. Each step leaves a file behind so the next person can see why we decided what we decided.

## The flow

| Step | Command | Output |
| --- | --- | --- |
| 1 | `/frame <problem>` | `work/<date>-<slug>/frame.md` |
| 2 | `/prototype <slug>` | `work/<date>-<slug>/prototype.html` |
| 3 | `/test-script <slug>` | `work/<date>-<slug>/test-script.md` |
| 4 | `/decision-log <slug>` | `work/<date>-<slug>/decision-log.md` |

## Folder convention

All work lives in `work/YYYY-MM-DD-<slug>/`, where the date is the day `/frame` ran and the slug is a short, lowercase name for the problem joined with hyphens (for example `work/2026-11-28-expense-approval/`). Later commands find the folder by slug. If more than one folder matches, use the newest. If none matches, stop and ask.

## Writing style for generated files

Plain words, short sentences, contractions welcome. Name real behaviour and real numbers. No filler, no marketing tone. Don't invent findings: if a section needs data the team hasn't gathered yet, leave a clear `TODO` instead.

## Reference

`examples/expense-approval/` is a complete worked example (fictional). Match its depth and tone.
