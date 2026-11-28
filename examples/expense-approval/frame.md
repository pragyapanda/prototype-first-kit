# Frame: Expense approval from one card

> Fictional example. Tallowmere Freight, every person and every number here are invented to show how the kit works.

Date: 2026-11-28
Owner: Product team, Tallowmere Freight (fictional)

## Problem

Team leads at Tallowmere approve about 40 expense claims a month each. Today every claim means logging in to the finance tool, opening the claim, opening the receipt and checking it against the policy PDF by hand. Claims sit for a median of 6 days, and the finance team chases leads every month end.

## Target user

A team lead with 6 to 15 reports who approves expenses between other work, often on a phone. They don't know the expense policy by heart. Today they batch approvals once a week, or when finance chases them.

## What we believe

- Leads delay approvals because each one takes too many steps, not because they distrust the claims.
- If the system checks the claim against policy and shows the result, leads will trust that check.
- Leads will approve from a single summary card without opening the receipt.
- Leads will use "send back" with a reason instead of approving something they're unsure about.
- Faster approvals will shorten time to reimbursement enough that employees notice.

## Riskiest assumption

Team leads will approve a claim from a summary card with an automatic policy check, without opening the receipt.

Why this one: the whole idea depends on it. If leads still open every receipt, the card saves almost no time and we've built a nicer version of today's flow. We have no data on how much leads trust an automatic check.

## Success signal

4 of 5 leads approve the in policy claims from the card alone (no receipt opened) in under 30 seconds each.

Kill signal: 3 or more leads open the receipt on every claim, including the small in policy ones.

## Out of scope for this test

Employee side (submitting claims), finance export, delegation when a lead is on leave, multicurrency, and how the policy check works under the hood.

## Assumptions made while framing

- Policy limits used in the prototype (taxi under €80, team meals under €35 per head, hotels under €550 per night) are invented.
- Participants are approvers, not finance staff.
