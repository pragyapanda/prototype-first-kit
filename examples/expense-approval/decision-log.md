# Decision log: Expense approval from one card

> Fictional example. These test findings are invented to show what a finished decision log looks like. Tallowmere Freight and every participant are made up. No real sessions took place.

Date: 2026-12-03
Sessions: 5 team leads, 2026-12-01 to 2026-12-02, 25 minutes each, remote with screen share

## What we tested

Riskiest assumption: team leads will approve a claim from a summary card with an automatic policy check, without opening the receipt.
Success signal: 4 of 5 leads approve the in policy claims from the card alone in under 30 seconds each.
Kill signal: 3 or more leads open the receipt on every claim.

## What participants did

| Finding | Evidence (behaviour) | Participants |
| --- | --- | --- |
| Small in policy claims get approved from the card | 5 of 5 approved the €46 taxi without opening the receipt. Median time 11 s, slowest 19 s. | P1, P2, P3, P4, P5 |
| Above roughly €100, leads open the receipt anyway | 4 of 5 opened the receipt on the €182 team lunch before approving, even though the card showed "Within policy". Median time 41 s. | P1, P2, P4, P5 |
| What they check on the receipt is the attendee list | The 4 who opened the lunch receipt scrolled straight to the attendee line and returned to the card within 8 s. None zoomed into totals. | P1, P2, P4, P5 |
| The policy flag works for clear breaches | 4 of 5 used "Send back" on the €612 hotel and picked "Over policy limit" as the reason. P3 approved it after opening the receipt. | P1, P2, P4, P5 (send back), P3 (approved) |
| Nobody looked for the policy document | 0 of 5 clicked "View policy". 2 hovered over the policy check line for more than 3 s. | P2, P5 (hover) |

Colour, not evidence: P4 said "I'd just approve all of these if it said green". She then opened the lunch receipt anyway.

## Against the signals

Success signal: hit for small claims only. 5 of 5 approved the taxi from the card in under 30 s. The lunch claim missed: 1 of 5 approved from the card alone.

Kill signal: not hit. Nobody opened the receipt on every claim. Nobody opened it on the taxi at all, and each lead opened 1 or 2 of the 3 receipts.

## Decision: GO (narrowed)

Leads trust the automatic check for small claims and use "Send back" for clear breaches, which is most of the monthly volume. They don't yet trust it for shared costs like team meals, where what they actually verify is who attended. We'll build card approval for single person claims and keep the receipt one tap away for shared ones.

## What we still don't know

- Whether trust holds after a lead approves a claim that later turns out to be wrong.
- Whether showing attendees on the card removes the need to open the receipt for team meals. This is the next thing to test.
- Behaviour on a real phone with a real notification. All sessions used a laptop browser.
- Whether the €100 boundary is real or a side effect of our three example amounts.

## Next step

Write the PRD for card approval covering single person claims, the policy check display, and "Send back" with reasons. In parallel, run `/frame` on "leads approve shared meal claims when attendees are shown on the card" and test with five more leads.
