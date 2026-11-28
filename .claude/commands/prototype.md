---
description: Build a single file clickable HTML prototype of the riskiest flow
argument-hint: <slug>
---

Build a clickable prototype that tests the riskiest assumption from the frame.

Slug: $ARGUMENTS

## Steps

1. Find the newest folder in `work/` whose name ends with the slug above. Read its `frame.md`. If there's no slug, use the newest folder in `work/`. If there's no `frame.md`, tell the user to run `/frame` first and stop.
2. Identify the one flow a participant must go through for us to observe the success or kill signal. Write it down as three to six screens before you write any HTML.
3. Write `prototype.html` into the same folder.
4. Open it in a browser if you can (for example with Playwright) and check that every button leads somewhere and the console shows no errors. If you can't run a browser, say so.
5. Reply with the file path, the list of screens, and the next command: `/test-script <slug>`.

## Rules for the prototype

- One self contained HTML file. Inline CSS and JavaScript. No external scripts, fonts, images or network calls, so it opens offline by double clicking.
- Only the riskiest flow. Every screen must help observe the success or kill signal. Anything else is a dead end that shows a small "Not part of this test" note.
- Realistic but invented content: plausible names, amounts and dates. Never use real companies or people.
- Looks finished enough that participants react to the idea, not the styling. Neutral palette, readable type, works at phone and laptop widths.
- Screens are `<section>` elements shown one at a time. Navigation uses buttons with `data-go="<screen-id>"`. Add a small "Restart" link in a corner so the facilitator can reset between participants.
- Log each screen change and click to `window.protoLog` (an array of `{t, screen, action}`) and add a hidden facilitator panel toggled with the `?` key that shows the log with timings. This lets the facilitator record what people did, not what they said.
- Add a visible but subtle "Prototype" label so nobody mistakes it for a live product.
