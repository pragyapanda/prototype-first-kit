# Why prototype first

<!-- DRAFT: replace with your own words -->
I build a prototype before I write a spec. On the AI and fintech products I work on, the expensive mistakes rarely come from a badly worded requirement. They come from a confident assumption nobody checked until engineering had already built around it. A clickable prototype in front of five people is the cheapest check I know, and with Claude Code I can build one in an afternoon.

## The problem with starting from a PRD

<!-- DRAFT: replace with your own words -->
A PRD reads as finished. Once it's written and reviewed, everyone treats its assumptions as settled, and the team starts arguing about edge cases for a flow nobody has tried. Stakeholders approve what they picture while reading, and each person pictures something slightly different. Those differences surface later, in design review or in UAT, when changing course costs far more.

## What a prototype tests that a document can't

<!-- DRAFT: replace with your own words -->
A document can tell you whether people agree with an idea. A prototype tells you whether they can use it. You see where someone hesitates, what they expected a button to do, which label they misread, and whether they finish the task at all. None of that shows up in comments on a spec. It only shows up when someone clicks.

## Riskiest assumption first

<!-- DRAFT: replace with your own words -->
Every idea rests on a few assumptions, and usually one of them would sink it if it turned out wrong. That's the one I prototype. If a screen doesn't help test it, I leave the screen out. The prototype doesn't need settings, error states or a login page. It needs the one flow where the idea lives or dies, built well enough that people react to it honestly.

## What users did, not what they said

<!-- DRAFT: replace with your own words -->
People are generous in interviews. They'll say they'd use a feature, that a flow makes sense, that they'd pay for it. What they do is a better guide. So every finding in the decision log cites behaviour: who completed the task, who gave up, where someone went back a step. A quote can add colour to a finding, but it can't carry one on its own.

## When this doesn't work

<!-- DRAFT: replace with your own words -->
Some problems don't fit a clickable flow. Back end migrations, regulatory changes and pricing logic usually need analysis more than a screen. A prototype also can't tell you whether a model will hold up on real data; for that you need evals. And it won't help much if the riskiest assumption is about the market rather than the experience. In those cases I write the analysis first and prototype later, or not at all.

## Where the PRD fits afterwards

<!-- DRAFT: replace with your own words -->
I still write PRDs. I write them after the decision log says go, so they describe something people have already used. The prototype becomes a reference the team can click instead of a paragraph they have to interpret, and the decision log explains why the scope looks the way it does. The spec gets shorter because the hardest questions already have answers.
