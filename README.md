# prototype-first-kit

From a problem statement to a clickable prototype and a user test script in one afternoon, with Claude Code.

## Start here

Teams often spend weeks writing a detailed spec for a new feature (a PRD, or product requirements document), build it, and only then learn that people don't want it or can't use it. A cheaper path is to make a prototype first: a rough, clickable version of the screen that looks real but has nothing real behind it. Put it in front of five people, watch what they do, and decide.

This kit walks you through that in one afternoon using Claude Code, an AI assistant that runs on your computer. You describe the problem in a sentence. It helps you name the one guess that would sink the idea if it's wrong, builds a prototype that tests that guess, writes the script for your five test sessions, and turns your notes into a go, pivot or stop decision.

For example, "Team leads take a week to approve expense claims" becomes a clickable approval screen, a test script and a decision backed by what testers actually did. You can try that prototype below.

Who it's for: product managers, designers and founders who want evidence before they commit to building.

![The expense approval example prototype](docs/screenshots/expense-approval.png)

Live example: [expense approval prototype](https://pragyapanda.github.io/prototype-first-kit/examples/expense-approval/prototype.html) (fictional company, invented data). Press `?` on the page to see the facilitator log.

## The idea

Prototype before PRD. Pick the one assumption that would sink the idea if it's wrong, build just enough to test it, watch five people use it, and decide. Write the PRD only after the decision says go. Every claim in the decision log cites what people did, not what they said they'd do.

The working agreement lives in [`CLAUDE.md`](CLAUDE.md), so Claude follows it in every session.

## The flow

```
/frame ──▶ /prototype ──▶ /test-script ──▶ run 5 sessions ──▶ /decision-log
```

| Step | Command | You get | Time |
| --- | --- | --- | --- |
| 1 | `/frame <problem>` | One page with problem, target user, riskiest assumption, success and kill signals | 20 min |
| 2 | `/prototype <slug>` | A single self contained HTML file of the riskiest flow, with a facilitator log | 45 min |
| 3 | `/test-script <slug>` | A five participant script with screener, tasks and non leading questions | 20 min |
| 4 | `/decision-log <slug> <notes>` | Findings backed by behaviour and a go, pivot or stop call | 30 min |

Each command writes into a dated folder, for example `work/2026-11-28-expense-approval/frame.md`. Later commands find the folder by its slug.

## Use this template

1. Click **Use this template** on GitHub and create your own repo (or clone this one).
2. Open the folder in a terminal and start Claude Code with `claude`.
3. Run `/frame` with your problem, for example:
   `/frame Team leads take a week to approve expense claims and finance chases them every month end`
4. Follow the next command Claude suggests at the end of each step.
5. Open `prototype.html` in any browser. It works offline, so you can share the file or host it on GitHub Pages.

`work/` is ignored by git so drafts stay local. Remove the `work/*` lines from `.gitignore` if you want to commit them.

## What's inside

```
CLAUDE.md                       working agreement Claude follows
.claude/commands/               the four slash commands
examples/expense-approval/      a complete fictional worked example
docs/why-prototype-first.md     the reasoning behind the practice
work/                           your output lands here
```

The example in [`examples/expense-approval/`](examples/expense-approval/) shows a full run: [frame](examples/expense-approval/frame.md), [prototype](examples/expense-approval/prototype.html), [test script](examples/expense-approval/test-script.md) and [decision log](examples/expense-approval/decision-log.md). The company, people and test findings are invented.

## Built with Claude Code

This kit was built with [Claude Code](https://docs.claude.com/en/docs/claude-code/overview), and it runs on Claude Code's [custom slash commands](https://docs.claude.com/en/docs/claude-code/slash-commands).

## License

[MIT](LICENSE), 2026, Pragya Panda.
