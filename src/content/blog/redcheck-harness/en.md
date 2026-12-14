---
title: "A gate outside the model"
description: "Before letting agents work on RedCheck at night, I built a harness that checks every tool call against a contract a person signed. Specs, contracts, a gate that fails closed, and what the first night run found."
date: 2026-12-05
type: article
project: redcheck
series:
  id: building-redcheck
  title: "Building RedCheck"
  part: 19
  arc: "Working with Agents"
topics: [ai, devops]
---

For most of RedCheck's life, I wrote the code and an assistant helped. By
December the balance had flipped: agents were writing most of it, and I
was reviewing. The next step was obvious and a little scary. I wanted
them to work at night, while I slept, on small tasks I'd picked during
the day.

The problem is trust. Telling a model "only touch these files" in a
prompt is a request, not a guarantee. A long session drifts, a
confused agent "fixes" a test by deleting it, and a command chained
with `;` can hide a second action you never read. If something goes
wrong at 3 a.m., I want to know it couldn't have gone wrong in the
first place.

So before the first night run I built `redcheck-harness`. The core idea
comes from [Yema](https://github.com/gonzalezpazmonica/yema): keep the
rules outside the model, in a place the model can't argue with.

## Specs and contracts

Two documents, with two different jobs.

**A spec says what to build.** It's Markdown in the work repo, committed
before the work starts, with four sections; context, requirements,
acceptance criteria and what's out of scope. The acceptance criteria are
a table the harness reads, each row with a command that has to pass.

**A contract says what the agent may do to build it.** It's JSON:
which paths it can write, which commands it can run, until when, how
many actions it can spend, and which postconditions must pass before
the work counts as done. The contract also stores the spec's SHA-256.
If someone edits the spec after the contract was written, the harness
refuses to activate or check it until a new version of the contract
exists. You can't move the goalposts quietly, in either direction.

The rule that matters most is who activates a contract. An agent can
draft one from a spec. Only a person can make it active, by typing its
id at a terminal. The agent never approves or widens its own powers.

## The gate

A model can't touch your files. It only asks for tools, and the program
around it (Claude Code, Codex, OpenCode) runs them. All three can run a
hook before every tool call. My hook is the gate; it reads the call,
compares it with the active contract, and answers allow or deny, with a
reason the model reads.

```mermaid
flowchart TD
    A("Model asks<br/>for a tool")
    B("Agent<br/>(Claude Code, Codex, OpenCode)")
    C("Gate")
    D("Active contract")
    E("Allow or deny,<br/>with a reason")
    F("Evidence log")
    A --> B
    B --> C
    D --> C
    C --> E
    C --> F
```

It fails closed. No contract means read-only. Any error or ambiguity
means deny. Some of the rules it ended up with:

- **Commands are read the way the shell reads them.** Operators outside
  quotes (`;`, `&&`, `|`, `>`), `$` and backticks are denied, because
  they can hide an action the gate never sees. The one exception is
  `cd <repo> && <command>`.
- **Commands must be in the contract**, with arguments allowed after
  them. `npm run test` doesn't open the door to `npx vitest run`.
- **Commit messages follow `type: what changed`.** Anything else is
  denied, with the format in the reason.
- **Pushes come in one shape only**, `git push -u origin <branch>`. No
  force, no tags, no deletions, and never the main branch. At night,
  only `agent/...` branches.
- **The gate never lets an agent change the harness itself.** The
  harness repo isn't connected to its own hook.

Every decision goes into an evidence log, one JSON line per call, each
line carrying the hash of the previous one. Change or delete a line and
the chain breaks, and `harness evidence` says so. Reads are free; every
write or command spends budget from the contract, so a looping agent
runs out instead of running forever.

## Day and night

By day I'm there. One interactive session, the contract active, and
when the agent thinks it's done, `harness check` runs every
postcondition on the last commit and prints a report.

By night I'm not. I approve a plan before going to bed; a list of
tasks, each with its spec and a timeout. The night loop starts a fresh
agent for each task, keeps its state in files so it can resume after a
crash, and gives each task its own `agent/night-*` branch. Nothing is
merged or pushed to main. In the morning, `harness review` walks me
through each branch; merge it, delete it or skip it.

## The first night

The first trial was deliberately boring. Two utility files in the
frontend had no tests, so I wrote two specs that asked for tests and
nothing else. The contract only let the agent write test files.

It took two minutes and fourteen seconds. Two tasks, two branches, both
postconditions passing on both, 12 of the 80 actions the contract
allowed. The gate denied three things; twice a chained command, once a
command that wasn't in the list. Each time the agent read the reason,
ran the commands one by one, and carried on.

![A terminal running "python3 -m harness evidence C-0004": 23 decisions, 20 allowed, 3 denied, chain intact, 12 effects used, the three denied commands with their reasons, and two passing postconditions.](./gate-evidence.webp "The evidence of the first night run.")

The most useful line wasn't in the tests. Both agents wrote, in their
summary for the morning, that `npx tsc -b --noEmit` failed on the login
page; a `locale` prop that the Google button's type doesn't accept. It
was outside the spec, so neither touched it. RedCheck's production
build doesn't type-check, so nothing had caught it in months. That same
button became a whole afternoon of work the next day
([part 22](/blog/redcheck-google-button/)).

## What changed in how I work

Since that night, every change in every RedCheck repo starts with a
spec. You can see it in the git history; almost every `feat:` or `fix:`
commit has a `docs: add ... spec` right before it. In the nine days
after December 5, the gate made 4,437 decisions across almost a hundred
contracts, and denied 145.

Most denials are the boring, useful kind. The largest group is an agent
trying to write before I'd activated anything. Others are a command
the contract didn't list, a contract that had run out of budget, a
commit message in the wrong shape, or a contract whose start time
hadn't arrived yet. Every one of them is a moment where the agent had
to stop and ask instead of improvising.

A few rules came from watching it work, not from planning:

- **The agent is told the contract.** At first the agent learned the
  rules one denial at a time. Now a second hook gives it a summary of
  the active contract when the session starts. It only informs; the
  gate still decides.
- **Memory is append-only.** Agents can leave notes for the next
  session, but only as new files in an inbox outside the repo. The
  morning review offers a small pull request with them, and only what I
  merge counts as reviewed.
- **Opus plans, Sonnet types.** With Claude Code, the session runs on
  Opus, which can hand code it has already decided to a cheaper model.
  The night report shows the cost per model.
- **No typographic tells.** Agents can't add long dashes, arrows,
  emojis or curly quotes to anything they write, and colons in prose
  are rationed. That rule has its own story
  ([part 24](/blog/redcheck-landing-redesign/)).

## What it can't do

The gate sees calls, not what happens inside them. If a contract allows
`npm run test`, the tests can do whatever the tests do. That's why it
pairs with the agent's own sandbox instead of replacing it, and why the
README says so in its first screen.

It also doesn't make the specs good. A vague spec with a loose
contract produces vague work, just with a perfect audit trail. The
harness moved my effort from typing code to writing specs, and that
turned out to be the harder and more useful half.

## What I took away

- A rule in a prompt is a request. A rule in a hook is a rule.
- Fail closed. The day you're not watching is the day the ambiguous
  case shows up.
- The agent should never approve its own permissions, even when it
  writes them.
- Read the agent's notes, not just its diff. The best finding of the
  first night was outside the task.

The harness is open source, like the rest of RedCheck, and it's still a
learning project. Every piece in it exists because I wanted to
understand what a harness actually does.
