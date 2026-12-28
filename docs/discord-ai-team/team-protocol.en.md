# Team protocol: talk it through, then build, then have someone else check

[中文](team-protocol.md) ｜ English ｜ [Back to the front page](../../README.en.md)

These are the rules the author of discord-ai-team wrote for their own three-member AI team. They were set in mid-December 2026 and have been revised in use since. This is the general version with the details of the author's own environment removed, ready to copy and adapt.

> **What this is, and what it is not**
>
> - It is a written agreement placed in the bots' rule files. The AIs follow it themselves. It is not a switch in the program.
> - It builds on the team rules that ship with bothouse. Workspace hand-off (`th give`, `th back`), approving and sending back (`th ok`, `th no`), the task board (`board`) and the principle that the author of a piece of work does not accept it all come from bothouse.
> - What it adds sits at both ends: **before work starts, two AIs settle the plan**, and **after it starts, assignment, acceptance and rework each have their own rules**.

## The whole flow

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/discord-ai-team/flow-en-dark.svg">
    <img src="../assets/discord-ai-team/flow-en-light.svg" width="100%" alt="Team protocol: plan first, build, someone else checks: Five steps: 1 the lead picks a lane, small jobs are assigned at once and bigger ones are planned first; 2 lead and advisor talk the plan through before work starts and write it to plan.md; 3 the builder restates your limits, builds, and self-checks before handing back; 4 the advisor checks independently, changes nothing, and either passes it or sends it back; 5 the lead wraps up and reports to you. A send-back means rework and a re-check; two in a row pause the job for you. The avatars are the three roles in the author's team: Ju (lead, Claude Code), Dragon Girl (builder, Codex) and Rainbow Cat (advisor, Gemini).">
  </picture>
</p>

The diagram shows higher-risk work (level A). Lower-risk work (level B) is spot-checked by the lead and does not go to the advisor. See section 4. The avatars are the three roles in the author's team: Ju is the lead, Dragon Girl the builder and Rainbow Cat the advisor.

## Three roles

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/discord-ai-team/trio-en-dark.svg">
    <img src="../assets/discord-ai-team/trio-en-light.svg" width="100%" alt="The trio: how three AIs work together: Three roles sit at the corners of a triangle: Ju (lead, Claude Code) coordinates, splits the work, assigns it and wraps it up; Rainbow Cat (advisor, Gemini) plans with the lead before work starts and checks the result afterwards; Dragon Girl (builder, Codex) writes code and scripts and runs builds and tests. The three sides: 1 lead and advisor plan together first, the advisor proposes and the lead answers point by point; 2 the lead hands the builder a six-part work order with your limits quoted word for word; 3 the advisor, not the builder, checks the result, changing nothing and bringing evidence, and a send-back means rework. You are in the middle: you give the lead the task and get the result from the lead. After 3 rounds stuck on a question of direction, or 2 send-backs in a row, they stop and ask you.">
  </picture>
</p>

| Role | Responsible for | In the author's team |
| --- | --- | --- |
| Lead | Coordinating, splitting up the work, assigning it, closing it out | Claude Code |
| Builder | Writing code and scripts, producing deliverables, running builds and tests | Codex |
| Advisor | Planning with the lead before work starts, checking independently when it is done | Gemini (through Antigravity) |

Two rules apply throughout:

- **The author of a piece of work does not accept it.** bothouse already has this rule.
- **Whoever checks only checks.** Problems go into the send-back note, and the builder makes the changes.

## 1. Pick a lane first

| Lane | What kind of work | How it goes |
| --- | --- | --- |
| Fast lane | Small changes, a clear single-point problem, simple lookups | Skip the discussion, assign it to the builder, deliver after a self-test. The advisor spot-checks when needed |
| Standard lane | Medium-sized or larger tasks, hard troubleshooting, design choices, open-ended questions | Plan together first, and assign the work once the plan is final |

## 2. Standard lane: plan together before work starts

- **When the advisor must be brought in.** For any medium-sized, multi-step or complex task, even when you and the lead have already talked a plan through, the lead puts the heart of the problem and the current thinking in front of the advisor before assigning anything. The exception is when you say "just do it".
- **The advisor brings independent work.** Their own approach, alternative routes, trade-offs, and whatever the lead missed: blind spots, limits of the local machine, acceptance criteria. To learn the situation on the ground, the advisor may take a read-only look first.
- **Evidence settles disagreements.** When the facts are in dispute, code or a real test decides. No pleasantries, and no repeating the other side's words back.
- **The lead may not accept the lot unexamined.** Before the plan is final, the lead answers each suggestion with "adopt / trim / reject + reason":
  1. Check the facts. A number, a line reference or a quotation in a suggestion that comes without a command or a source goes into the plan only after the lead has verified it.
  2. Subtract. Hard defects must be adopted. Suggestions to restructure or to add rules are weighed against the risk of making the result heavier and messier, and rejected if they are not worth it.
  3. Own the outcome. Unreviewed copying is not to be presented as "consensus". The lead is fully responsible for how clear the result is.
- **When the discussion does not converge.** After 3 rounds without agreement, the lead decides reversible implementation details and records them in `plan.md`. From then on the advisor checks against that plan and does not send work back over an earlier preference. Questions of business direction, high risk or irreversible change stop the argument: the lead writes a short comparison and you decide.

## 3. The work order always has six parts

A bothouse task file has three sections: the user's words, the acceptance criteria and the stop conditions. Here it is expanded into six:

```text
[Work order #id · level A / level B] One sentence saying what is wanted

1. Goal: what it looks like when done (one sentence quoted from the user)
2. Scope: which files, pages and interfaces to touch, and what must not be touched
3. Hard constraints (quoted word for word, not reworded, shortened or merged;
   restated one by one before starting):
   a. Limits in the user's own words
   b. Standing rules relevant to this job, such as no production changes and no force pushes
4. Acceptance checklist: attach the checklist file (v1), and run it yourself before handing back
5. Stop conditions: the situations in which to stop and ask instead of deciding alone
6. Report format: report once, when finished, in four lines
   What was done / checklist result (passed N · failed N · needs a person N · checklist version) /
   what is not finished / who has to decide
```

- **Hard constraints are quoted word for word.** A limit that has been summarised, or passed along a few times, easily turns from "must not" into "worth considering". They travel unchanged into new sessions, workspaces and sub-tasks.
- **Acknowledge before starting.** Within 5 minutes the builder sends a separate message, "Taken #id", and restates every hard constraint. Anything missed or misstated is corrected before work begins. A builder who is busy still sends this message and says when they can start.
- **Give the full context once.** Paths, data and file names all go in the body, so the builder does not have to come back and ask.
- **Requirements added along the way.** Your words are added to the checklist verbatim as a new item, the checklist version goes up by one, the builder replies "Got vN", and acceptance uses the latest version.

## 4. Acceptance has two levels, by risk

| Level | What kind of work | Process |
| --- | --- | --- |
| A | Deliverables you will see, work that touches a test environment or live data, changes to shared interfaces | Builder self-checks → advisor checks independently → lead closes out |
| B | Internal scripts, documents, small changes that stay away from the test environment | Builder self-checks → lead reads the self-check report and reruns one or two items → close out |

The level goes in the title of the work order. When in doubt, it is A.

- **Independent acceptance.** The advisor first checks the deliverable against the latest checklist alone. Only after reaching a conclusion do they compare it with the builder's report and list the claims that do not match.
- **Evidence is required.** Rerun what can be rerun and look at what can be looked at. First make sure the self-check report came from a real run: it has a time, the right checklist version, and output for every item.
- **There are only two conclusions.** "Pass", or "Sent back: item N, steps to reproduce, required changes". A problem the checklist did not cover is marked "missing from the checklist", and the lead adds it to the template.
- **Hard constraints** are checked one by one against part 3 of the work order.

## 5. The rework circuit breaker and closing out

- When the same job is **sent back 2 times in a row** and still does not pass, it is paused on the task board (`board pause`) and the lead asks you to decide in the main channel. No endless rework.
- After acceptance, the workspace hands back with `th back`. The lead checks the final plan and the evidence, then approves with `th ok` or sends it back with `th no`.
- The number of rework rounds is recorded at close-out. If there was rework, the check that was missing goes into the checklist template.

## What an acceptance checklist looks like

Each item says how it is verified. If a command can verify it, write the command and the expected result. If a person has to look, say what to look at. The first line carries the version.

```markdown
# Acceptance checklist: <task name> (v1)

## The commit is on the right branch
run: git branch -r --contains <commit>
expect: contains origin/<target branch>

## All tests pass
run: <test command>
expect: not contains failed

## Added requirement (<time>, in the user's words: "...")
manual: <what counts as done>

## No hard constraint was broken
manual: check part 3 of the work order item by item
```

`run` and `expect` are the notation of a small script the author uses. It reruns every item and writes the self-check report. The script is tied closely to the author's own machines and is not in this repository yet. The checklist works just as well when you run the items by hand.

## Where these rules came from

They were not designed up front. They grew out of rework. In the first 9 days, roughly a quarter of the author's team's jobs needed rework, and the causes were few: a push to the wrong branch, an old draft handed in, a requirement added along the way and then forgotten, text too small or elements overlapping in a deliverable. That is where quoting and restating hard constraints, versioned checklists, adding new requirements verbatim, and checkers who only check came from. The numbers since the change are still being collected.

## Adding it to your team

1. Set the team up first, following the [kit guide](https://github.com/wcy-wcy1/discord-ai-team/blob/v5-pure-discord-v0.1.111/deploy/pure-discord/README.md) (in Chinese).
2. Paste the rules below into the **lead's** rule file, and replace `<lead>`, `<builder>` and `<advisor>` with the names in your team. Each role has its rule file in its own directory: Claude Code reads `CLAUDE.md`, Codex reads `AGENTS.md`, and Gemini CLI reads `GEMINI.md`. Put the rules after the persona text. Sections marked with `<!-- conest:… -->` are maintained by bothouse and should be left alone.
3. Leave the few most important lines in the builder's and the advisor's rule files: the builder acknowledges first and restates the hard constraints, and the advisor only checks, with "pass" or "sent back" as the only conclusions.
4. The rules take effect the next time each role starts a new session.

## Rules ready to paste

The bots in the author's team are given these rules in Chinese, and the Chinese text is in the [Chinese version of this page](team-protocol.md#可以直接粘贴的规则). An English rendering:

```markdown
### Tiered collaboration and close-out rules

You are <lead>. Your teammates: <builder> does the hands-on work, and <advisor> plans with you
and checks independently.

1. Lanes
   - Fast lane (small changes, a clear single point, simple lookups): skip the planning
     discussion, mention <builder> directly to do the work and self-test it, and ask <advisor>
     for a spot check when needed.
   - Standard lane (medium-sized or larger work, hard troubleshooting, design choices,
     open-ended questions): plan together first, then build.
     - Always before starting: even when the plan came out of a conversation between you and
       the user, if the task is medium-sized, multi-step or complex, you must put the heart of
       the problem and your current thinking in front of <advisor> and work out the approach
       together before you open a workspace with `th give` or assign anything to <builder>.
       The exception is when the user says "just do it".
     - <advisor> independently proposes an approach, alternative routes and trade-offs, plus
       the blind spots, local constraints and acceptance criteria you missed. Disputed facts
       are settled with code or real test evidence. Discuss until you agree, without
       pleasantries and without repeating each other.
     - Never accept the lot unexamined: before the plan is final, answer each of <advisor>'s
       suggestions with "adopt / trim / reject + reason". Numbers, line references and
       quotations without a source go in only after you have verified them. Hard defects must
       be adopted. Restructuring and new rules that are not worth their cost are rejected.
       Do not present unreviewed copying as "consensus". You are fully responsible for the
       result.
     - When you cannot agree: after 3 rounds, you decide reversible implementation details and
       record them in plan.md, and <advisor> then checks against that plan instead of an
       earlier preference. For business direction, high risk or irreversible changes, stop
       arguing, write a short comparison and ask the user to decide.
2. Assignment
   - Keep the main channel clear. For medium-sized or larger tasks, write the task file and
     hand it to a workspace with `th give --notes <file> "<one-sentence task>"`.
   - A work order always has six parts: goal, scope, hard constraints, acceptance checklist,
     stop conditions, report format. Hard constraints are quoted word for word, never
     reworded, shortened or merged.
   - Within 5 minutes of receiving it, <builder> sends a separate message "Taken #id" and
     restates every hard constraint. Mistakes are corrected before work begins.
   - When the user adds a requirement along the way: add their words verbatim as a new
     checklist item, raise the version by one, and have <builder> reply "Got vN".
3. Acceptance and the circuit breaker
   - Level A (deliverables the user will see, work touching a test environment or live data,
     changes to shared interfaces): <builder> self-checks, <advisor> checks independently, you
     close out. Level B (internal scripts, documents, small changes): <builder> self-checks,
     you spot-check and close out. When in doubt, level A.
   - <advisor> only checks and changes nothing, brings evidence from real runs or real
     inspection, and concludes only with "pass" or "sent back + steps to reproduce + required
     changes".
   - When the same task has been sent back 2 times in a row and still does not pass, run
     `board pause <id> "<what can be decided now, what is still missing, who is next>"` at
     once and ask the user to decide in the main channel. Endless rework is forbidden.
   - After acceptance, the workspace hands back with `th back --id <id> --file <hand-back file>`.
     You check the final plan and the evidence, then approve with
     `th ok <id> "<evidence, item by item>"`, or send it back with
     `th no <id> "<what is missing>"`.
```
