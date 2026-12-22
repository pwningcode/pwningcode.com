---
title: 'My AI workflow has one rule: the builder never grades its own work'
description: "Work went from weeks to hours. Speed was the easy part. Getting AI agents to ship work that actually works took one rule and a few blind agents."
pubDate: 2026-12-22
draft: false
tags: ['claude-code', 'agents', 'pipebrain']
cover:
  pull: "The agent that builds something is never the one that decides it works."
---

![Diagram titled "The builder never grades its own work." Four steps: Plan, Build, Grade, Verify. Grade is highlighted and sees only the diff and the criteria. A failed grade loops back to Build. A shared ledger runs underneath.](/notes/builder-never-grades-its-own-work/header.png)

Work went from weeks to hours. Speed was the easy part. Getting AI agents to ship work that actually works took one rule and a few blind agents.

## The one rule

In [my last post](/notes/replaced-by-ai/) I offered to write up the agent workflow behind our products. A lot of you asked for it, and some of you asked sharp questions. I’ll answer those as I go.

Here’s the short version. My whole AI workflow hangs on one rule: the agent that builds something is never the one that decides it works.

That sounds obvious. It wasn’t, at first. When I went agent-first last year, I’d ask an agent to build a feature. It wrote tests, the tests passed, and it told me it was done. It was confident. It was often wrong. AI can write code all night and pass thousands of tests, and the thing still doesn’t work.

The problem isn’t that agents lie. An agent that just spent an hour building something has a story about why it works. Ask it to check its own work and it checks the story.

So we split the job three ways:

- **One agent writes the acceptance criteria.** These are short, one-sentence checks of what “done” means, written before any code exists. I review and approve them.
- **A different agent builds against them.** Tests come first, written from the ticket. Then the code.
- **A third agent grades the result.**

The grader gets two things: the code change and the criteria. Nothing else. Not the plan, not the conversation, not the builder’s reasoning. Its instructions open with the reason why: “You did NOT see the conversation that produced this change — that is your entire value.”

So it starts from “this is probably wrong” and has nothing to be loyal to. If it can’t prove a criterion passed from the evidence, the answer is “unclear,” never “pass.” A failure goes back to a builder to fix, and the re-check looks only at what failed. If the loop keeps failing, it stops and escalates to me.

Zane asked in the comments whether tests just end up confirming whatever got built. They do, if the test writer sees the code first. Ours are written from the ticket before the code exists.

Kalyan asked about the opposite failure: tests green, product still wrong. When the loop gives up on a criterion, 9 times out of 10 the problem is how the criterion was worded, not the code. So the fix goes back to planning, where I rewrite the criterion, instead of into another retry.

## Where I sit

I joked last time that my title should be Product Micro-Manager. It’s more accurate than I meant it to be. Agents write almost everything now, including the requirements, after a few conversations with me. My job is saying yes or no at a few fixed points.

- **Before any code.** I approve the requirements and the acceptance criteria. This is the cheapest place to change my mind. Rewriting a sentence is a lot cheaper than rework.
- **While the work runs.** Agents stop only for decisions that are mine: anything a user sees, anything that costs money, anything that breaks a requirement. Technical choices are theirs within the framework/stack of the project.
- **At the end.** Agents stop at a stage we call verify. They can’t close their own work. I check what only a person can judge, like whether a screen matches the mockup, review the pull request, and merge.

A gate like this only works if answering it is fast. Otherwise I become the bottleneck for everything. So when an agent needs me, I get a push notification and a question with two to four choices, its recommendation first. Each question is written to make sense on its own, so I can answer from my phone without opening the session.

Everything I approve goes into a record, and that turned out to matter more than I expected. The record becomes memory. The next agent on the project starts with every requirement, decision and answer I’ve already given. It’s also an audit trail when something goes sideways and I need to know why.

One honest exception: UI. I still go back and forth on screens and have to be very specific. My best trick is to start from a template or a past project and write the UI requirements backward from it.

## Two sets of rules: one for the code, one for the business

The grader gets the attention, but one thing made more difference than I expected: writing the business requirements down where every agent reads them.

If you use coding agents, you probably already have a `CLAUDE.md`, or an `AGENTS.md` if you use Codex. It’s a file in the repo that every session reads first. We use ours for the technical rules: the stack, the patterns, and the commands that prove the work.

Requirements in Pipebrain are the same idea for the business side: what the product must do, for whom, and what it must never do. A few things made them work:

- **A requirement records a decision, not a description of the code.** The test: can this sentence become false without anyone deciding it should? “Settings has five tabs” can, so it isn’t a requirement. Without that test, every routine change turns into a requirement change nobody meant to approve.
- **I approve every version.** Work links to the exact approved version, and agents read it by reference, never as pasted text. A copy goes stale, and the stale copy is what gets built.
- **Cross-cutting requirements ride along with every piece of work.** These bind the whole project, like two from [DownBad](https://downbad.app/), our uptime monitor: every date and time shows in the viewer’s own time zone, and a feature isn’t done until the docs have a how-to for it. No agent has to remember to look them up. They arrive with every briefing, at their newest approved version.
- **Agents can’t quietly change them.** If doing the work right means changing an approved requirement, the agent files a proposal and the whole loop stops. Nothing gets built on a spec I haven’t approved.

Decisions are the other half. Inside an approved requirement, agents choose the design, the libraries and the order of work. When a choice is worth keeping, they write a decision record: what was decided and why, at the time. Once I accept a record, it’s never edited. A new record replaces it instead, so the chain shows how our thinking changed. Agents read the records before reopening a settled question, so I stop answering the same question twice.

## How a piece of work flows

The record lives in [Pipebrain](https://pipebrain.dev/), a tool we built for ourselves. It’s a ledger, not a bot. It stores requirements, work items, acceptance criteria, decisions and questions. It never runs an agent. The agents are ordinary Claude Code sessions that read from it and write back to it.

I start work by typing a plain sentence: “Orchestrate work on” and an issue number. The session already has its rules loaded (from `CLAUDE.md` and Pipebrain’s MCP connector), and the rules turn it into a fixed routine:

1. **Read one briefing.** A single call returns the issue, its criteria, the requirements it links to, the rules, and which branch to work on.
2. **Claim it.** The claim is a lock. It reserves the branch and a worktree (a separate checkout of the repo), so several agents can run side by side without stepping on each other.
3. **Ask, or move on.** If a decision is mine, the agent asks and works on something else. If it truly can’t continue, it marks the issue blocked.
4. **Build.** Tangled work stays in the main session. Independent pieces go to several sub-agents in parallel (a sub-agent is a separate Claude instance that starts with an empty context and gets only a written handoff). A single exact edit goes to a cheaper model.
5. **Grade.** The blind grader from the top of this post. Failures loop back to step 4.
6. **Ship.** The full check suite runs green, then one commit and a pull request.
7. **Stop at verify.** The session ends with a two-line report: the issue moved to verify, and anything that needs me. It also adds my manual steps to a checklist for the project, in the order I should do them.

![Diagram titled "Only a fresh-context grader can pass a criterion." An orchestrator session runs eight steps, from reading the work context to handing off, and records claims, questions, criterion states and status in the Pipebrain ledger. Building can go to implementer sub-agents. The code-verifier sub-agent sees only the diff and criteria and returns a verdict with evidence. A failure loops back to the build step. At the end, a person does the manual checks and merges.](/notes/builder-never-grades-its-own-work/workflow.png)

The part I’d copy first, even without our tooling: **the state lives in the record, not in the agent.** The claim, the branch, the questions, the criteria and the handoff notes are all written down outside the session. So killing a session is safe. The next one reads the record and picks up where the last one stopped.

That’s also my answer to davide78’s question about context rot, where a long session slowly forgets what it decided early on. For overnight runs, I use one fresh session per issue. Each one starts empty and loses nothing, because nothing important was ever kept only in its head. When a session hands work to a fixer, the fixer gets the grader’s findings and the criteria, not the whole history of how we got there.

## Context is a bias, not just a budget

Most advice about AI agents says to give them more context. Some of mine get less, on purpose.

Context isn’t only a cost in tokens. It carries the author’s assumptions along with it, and an agent that holds those assumptions can’t see past them. So for each agent I ask one question: **what would knowing more make it worse at?**

- **The grader** doesn’t see the plan or the conversation, so it can’t agree with the builder. It can only check behavior.
- **The plan reviewers** read a plan cold before any code is written. One looks for gaps and assumptions. The other checks the plan’s picture of the code against the actual code. Both would be useless if they’d absorbed the reasoning that produced the plan.
- **The summary writer.** Every issue gets a three-line summary for a person scanning the queue. The building agent used to write it, and the summaries came out full of file paths, function names and internal jargon. They looked plain to the agent, because it had just read all that code. So now a separate agent writes them. It gets an issue number and exactly two tools: read that issue, write its summary. It can’t read the repo at all. Its instructions say that if it ever finds it can read a file, “something is misconfigured.”

Builders need the full spec. Graders and reviewers need distance. Summary writers need the reader’s vocabulary, not the author’s.

## What broke

Most of what I know came from things that looked like they worked.

**The lock that never fired.** Early on, I worried agents would cheat. Not on purpose, but an agent with a failing test has two ways to make it pass, and one of them is editing the test. So we built a lock. Once a set of tests was approved, we stored a fingerprint of the test files, and any change to them rejected the work. It looked rigorous. When I finally checked, it had never run once in production. We deleted it. The blind grader replaced it, because it checks real behavior instead of guarding files.

**The rules that never arrived.** Every agent session gets its rules at the start: how to claim work, when to ask me, what never to do. Those rules were 19,285 characters long. Claude Code cuts that start-of-session text at 2 KB, so 2,048 characters arrived, about 10%. Five of our own acceptance checks said everything was fine. Every one of them tested what we sent. None tested what the agent received. Now the start-of-session text is a short index that says “go read your briefing,” and the full rules ride along with the briefing, which has no such limit.

**The grader that ate the budget.** The blind grader is the most important agent in the system. In one week it also used about 61% of all our tokens. It was re-grading the same criteria six to nine times per issue. The fix was a lower effort setting, and on a re-check, grading only what failed.

**The text nobody could read.** Agent-written issues and comments got so dense I couldn’t read them. We rewrote the rules in plain language and split off the summary writer I described above.

The habit behind every one of these fixes is the same. After a miss, I ask: “What did we learn, and how do we add it to the workflow so this can’t happen again?” We turned that habit into a skill the agents run themselves. When I make the same correction twice, the agent offers to capture it. It rewrites my correction as one general rule, then decides where the rule belongs: this project’s `CLAUDE.md` if it only applies here, the shared team rules if it applies everywhere, or a hook if code can check it. (A hook is a small script that runs before or after an agent’s action and can block it, so the rule is enforced, not just requested.) I approve the change, and it reaches every machine at the next session.

## What it costs, and when it’s overkill

Gregory asked the question I’d want answered too: how much of the time saved survives once you count review, failed runs and keeping the tools running?

Building the tools was a big up-front investment. Upkeep now is small and constant, about 10% of my time. Honestly, I spend less time on tooling than on upgrading npm packages. When a tool misbehaves, an agent fixes it for the next run, alongside the real work, so it doesn’t hold anything up.

It’s how we built DownBad. We thought an uptime monitor would be easy. It turned out to be one edge case after another, which is exactly the kind of work this process is for.

But I only use this for large projects. Small tasks go straight into a chat. Not everything needs a formal process and a 40-minute test suite.

## Honest limits

This isn’t airtight, and I’d rather say so than have you find out.

- **The evidence is still agent-reported.** When the grader says it ran the tests and saw the right result, the record believes it. Nothing re-runs the tests independently yet.
- **Most rules are conventions, not locks.** They hold because agents follow them. Only a few are enforced in code: a claim refuses a branch someone else holds, work can’t reach verify until every automatic check passes, and an agent can’t sign off a check that only a person can judge.
- **I’m the speed limit.** Agents can fill my verify queue faster than I can clear it.
- **It’s built for two people.** Me and my business partner, plus a lot of agents. I’d expect parts of it to break at ten.

## Try it on your own setup

I don’t think my setup fits everyone. So instead of taking my word for any of this, try something.

Paste this post into an AI agent that already knows how you work, and give it this prompt:

> Here’s an article about one developer’s agent workflow. You know how I work. Compare it with my current process: which two or three ideas would help me most, which would be overkill for my size and stack, and what is the smallest change I could try this week? Be specific, and tell me if none of it fits.

If you try it, [reply](https://www.indiehackers.com/post/my-ai-workflow-has-one-rule-the-builder-never-grades-its-own-work-HJGiYDqLPJKPeCZI5wNx) and tell me what it said to try first, what it called overkill, and whether you tried it and how it went. I’ll write up what I hear.

And thanks to everyone who asked questions on the first post. Most of this exists because you did.
