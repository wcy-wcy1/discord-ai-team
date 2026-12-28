<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/discord-ai-team/hero-en-dark.svg">
    <img src="docs/assets/discord-ai-team/hero-en-light.svg" width="100%" alt="discord-ai-team: One computer, one Discord server, an AI team on call. The picture shows the chibi avatars of three roles: Ju (Claude Code), Dragon Girl (Codex) and Rainbow Cat (Gemini).">
  </picture>
</p>

<p align="center">
  <a href="README.md">中文</a> ｜ <b>English</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/based%20on-bothouse%20v0.1.111-6d5cf0?style=flat-square" alt="based on bothouse v0.1.111">
  <img src="https://img.shields.io/badge/entry-Discord-2aa198?style=flat-square" alt="entry: Discord">
  <img src="https://img.shields.io/badge/runs%20on-Windows%20%C2%B7%20macOS-3b4252?style=flat-square" alt="runs on Windows and macOS">
  <img src="https://img.shields.io/badge/license-Apache--2.0-4a7c59?style=flat-square" alt="license: Apache-2.0">
  <img src="https://img.shields.io/badge/unofficial-personal%20build-8b8fa3?style=flat-square" alt="unofficial personal build">
</p>

<p align="center">
  <a href="#the-trio">The trio</a> ·
  <a href="#why-use-it">Why use it</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#three-steps-to-start">Three steps to start</a> ·
  <a href="#what-this-build-changes">What it changes</a> ·
  <a href="#coming-next">Coming next</a>
</p>

<p align="center">
  <b>Three AIs, one team that checks itself. Mention them in your channel and they start working on your computer.</b>
</p>

Turn Claude Code, Codex and Gemini CLI into three teammates living in one Discord server. Give one of them a task in a sentence, and it reads logs, edits code and runs tests on your own computer, then posts the result back in the channel. The signature is [the trio](#the-trio): a lead, a builder and an advisor that settle the plan first, then build, then have someone else check. No web lobby, no tunnelling, no second machine: one person, a whole AI dev team.

> This is an unofficial personal build maintained by [wcy-wcy1](https://github.com/wcy-wcy1), refined on top of the open-source project [bothouse](https://github.com/zuiho-kai/bothouse). For the official version, go to [zuiho-kai/bothouse](https://github.com/zuiho-kai/bothouse).
>
> The code in use is on the [`v5-pure-discord-v0.1.111`](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111) branch. `main` is an early archive.

## The trio

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/discord-ai-team/trio-en-dark.svg">
    <img src="docs/assets/discord-ai-team/trio-en-light.svg" width="100%" alt="The trio: how three AIs work together: Three roles sit at the corners of a triangle: Ju (lead, Claude Code) coordinates, splits the work, assigns it and wraps it up; Rainbow Cat (advisor, Gemini) plans with the lead before work starts and checks the result afterwards; Dragon Girl (builder, Codex) writes code and scripts and runs builds and tests. The three sides: 1 lead and advisor plan together first, the advisor proposes and the lead answers point by point; 2 the lead hands the builder a six-part work order with your limits quoted word for word; 3 the advisor, not the builder, checks the result, changing nothing and bringing evidence, and a send-back means rework. You are in the middle: you give the lead the task and get the result from the lead. After 3 rounds stuck on a question of direction, or 2 send-backs in a row, they stop and ask you.">
  </picture>
</p>

**An AI that plans the work, does the work and then declares it done is where things most often go wrong.** The signature of discord-ai-team is three AIs that keep each other in check: the lead thinks before assigning, the builder builds, and the advisor is there to find what is wrong. Nobody works alone, and nobody grades their own work.

- **① Plan together first.** For anything medium-sized or larger, the lead takes its thinking to the advisor before work starts. The advisor independently brings its own approach, alternatives and blind spots, and the lead answers each point with "adopt / trim / reject + reason". Accepting the lot unexamined is not allowed.
- **② Then hand out the work.** A six-part work order carries your constraints word for word. The builder restates each one before starting, and self-checks before handing back.
- **③ Someone else checks.** The author of a piece of work does not accept it. The advisor checks and changes nothing, brings evidence from real runs, and concludes only with "pass" or "sent back". A send-back means rework and another check.

You hand over the job and collect the result. After 3 rounds stuck on a question of direction, or 2 send-backs in a row on the same job, they stop and ask you: no endless debate, no endless rework. Not everything takes the full route either. Small changes go down the fast lane, straight to the builder.

Here is one job from start to finish:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/discord-ai-team/flow-en-dark.svg">
    <img src="docs/assets/discord-ai-team/flow-en-light.svg" width="100%" alt="Team protocol: plan first, build, someone else checks: Five steps: 1 the lead picks a lane, small jobs are assigned at once and bigger ones are planned first; 2 lead and advisor talk the plan through before work starts and write it to plan.md; 3 the builder restates your limits, builds, and self-checks before handing back; 4 the advisor checks independently, changes nothing, and either passes it or sends it back; 5 the lead wraps up and reports to you. A send-back means rework and a re-check; two in a row pause the job for you. The avatars are the three roles in the author's team: Ju (lead, Claude Code), Dragon Girl (builder, Codex) and Rainbow Cat (advisor, Gemini).">
  </picture>
</p>

<details>
<summary><b>In words: the rule at each stage</b></summary>

| Stage | Rule |
| --- | --- |
| Lanes | Small jobs take the fast lane and are assigned directly. Larger tasks, troubleshooting and design choices take the standard lane and start with a discussion |
| Joint planning | The advisor independently proposes an approach, alternatives and blind spots. The lead answers each point with "adopt / trim / reject + reason" and may not accept the lot unexamined |
| Final plan | After 3 rounds without agreement, the lead decides reversible details and records them in `plan.md`. Questions of direction go to you |
| Assignment | A six-part work order with your constraints quoted word for word. The builder restates each one before starting |
| Acceptance | The advisor checks independently, changes nothing, brings evidence from real runs, and concludes only with "pass" or "sent back" |
| Circuit breaker | Two send-backs in a row on the same job pause it and hand the decision to you. No endless rework |

</details>

All of this stands on bothouse. The rule that the author of a piece of work does not accept it, and the commands for handing back, approving, sending back and pausing, ship with bothouse. What this repository adds sits at both ends: two AIs settle the plan before work starts, and assignment, acceptance and rework each have their own rules afterwards. It is a written agreement placed in the bots' rule files and followed by the AIs themselves, not a switch in the program.

The full protocol, with rules ready to paste, is in the [team protocol document](docs/discord-ai-team/team-protocol.en.md). It is what the author wrote for their own team, and you can copy and adapt it.

## Why use it

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/discord-ai-team/why-en-dark.svg">
    <img src="docs/assets/discord-ai-team/why-en-light.svg" width="100%" alt="Why use discord-ai-team: Four reasons: one team.toml manifest and three commands set up the team; one computer is the whole setup and scheduling stays local; three everyday problems are fixed on top of bothouse v0.1.111 (build from source); no lock-in, the command and config are unchanged.">
  </picture>
</p>

The four points in words: one `team.toml` and three commands set up the whole team; scheduling stays on your machine with no extra relay server; three everyday problems are fixed on top of bothouse v0.1.111 (you need to [build from source](#building-from-source) to get them); and the command, configuration and data directory are unchanged, so you can go back to the original at any time.

There is more:

- **It hears you while it is busy.** A message sent while a bot is working is not lost. Claude Code takes it straight into the current turn, and the other members handle it next. To stop a bot, mention it and say “暂停” (pause).
- **Adding a machine is easy.** Run one copy on each computer and join the same Discord server. That is one team, and the computers do not need to reach each other.
- **It can decide who should answer.** In `smart` mode, messages that name nobody go to a small local model that picks who replies, through MLX on Apple Silicon or Ollama elsewhere. Routing costs no API fees.
- **12 ready-made personas with avatars.** Put an ID in the manifest and the role is ready, or bring your own prompt and avatar.
- **Codex stays out of your way.** The bots' Codex uses its own configuration directory, separate from the Codex sessions on your desktop.
- **Preview, diagnostics and rollback are built in.** `apply --dry-run` checks tokens and permissions first, `doctor` checks the proxy, routing and model endpoint, and the guide has rollback steps for when something goes wrong.
- **Used on Windows every day.** The author's own team runs on Windows daily, which is where the fixes above come from.

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/discord-ai-team/how-en-dark.svg">
    <img src="docs/assets/discord-ai-team/how-en-light.svg" width="100%" alt="How discord-ai-team works: Four steps: 1 you @mention an AI in a channel with one sentence; 2 the message reaches bothouse on your computer, with no extra relay server; 3 the matching command-line tool (Claude Code, Codex or Gemini CLI) reads logs, edits code and runs tests on that machine; 4 progress shows as a card and the result is posted back. A message sent mid-task is not lost.">
  </picture>
</p>

1. Each AI is its own Discord bot, with its own name, avatar and persona.
2. You mention it in a channel. The message reaches bothouse on your computer, which hands it to the matching command-line tool.
3. The work comes back to the channel as a progress card, followed by the result.

The program itself is bothouse, so the capabilities and usage described in the official documentation apply here too.

## Three steps to start

Have three things ready: Python 3.11 or later; the command-line tools you plan to use, installed and signed in (Claude Code, Codex, Gemini CLI); and one Discord application and bot per role, created in the Discord Developer Portal with Message Content Intent and Server Members Intent turned on. Keep each bot's token.

**Step 1: get the code**

```sh
git clone --depth 1 -b v5-pure-discord-v0.1.111 https://github.com/wcy-wcy1/discord-ai-team.git
cd discord-ai-team
```

**Step 2: write the manifest**

On Windows, run this in PowerShell. The macOS commands are in the collapsed block below.

```powershell
.\deploy\pure-discord\windows\Install-PureDiscord.ps1
python .\deploy\pure-discord\setup_discord.py init-manifest
$team = Join-Path $HOME '.bothouse\pure-discord\team.toml'
notepad $team
```

The whole team is one file like this:

```toml
[discord]
guild_id   = "<your server ID>"
allow_from = "<your Discord user ID>"   # take instructions from you only

[gate]
enabled = true
mode    = "addressed"                    # set "smart" to let a local model route unaddressed messages

[[roles]]
project    = "ju"
name       = "橘"
agent_type = "claudecode"
persona    = "ju"
token_env  = "DISCORD_JU_TOKEN"

[[roles]]
project            = "longniang"
name               = "龙娘"
agent_type         = "codex"
persona            = "longniang"
codex_home_isolate = true
token_env          = "DISCORD_LONGNIANG_TOKEN"
```

**Step 3: apply it, then mention a bot**

```powershell
python .\deploy\pure-discord\setup_discord.py apply $team --dry-run   # preview first
python .\deploy\pure-discord\setup_discord.py apply $team             # then apply; it prints invite links
```

Open the invite links to add the bots to your server, then run `apply` once more. The Codex role in the sample has to sign in once with its own configuration directory; the kit guide has the command. Finally run `bothouse daemon install` to start the background service, and mention a bot in Discord.

<details>
<summary><b>Commands for macOS</b></summary>

```bash
bash deploy/pure-discord/mac/install-bothouse-mac.sh
export PATH="$HOME/.local/bin:$PATH"
python3 deploy/pure-discord/setup_discord.py init-manifest
team="$HOME/.bothouse/pure-discord/team.toml"    # open it first and fill in the server ID and each bot's token
python3 deploy/pure-discord/setup_discord.py apply "$team" --dry-run
python3 deploy/pure-discord/setup_discord.py apply "$team"
```

The invite, sign-in and start steps are the same as on Windows.

</details>

The [kit guide](https://github.com/wcy-wcy1/discord-ai-team/blob/v5-pure-discord-v0.1.111/deploy/pure-discord/README.md) (in Chinese) has the full steps, including smart mode, diagnostics and rollback.

## What this build changes

It starts from bothouse v0.1.111 and works on one setup only, a Discord team on a single computer:

| Area | discord-ai-team |
| --- | --- |
| Scope | Small and focused: a Discord team on a single machine |
| Connecting Discord | One `team.toml` and three commands, with a preview and diagnostics |
| Team rules | An added team protocol, [the trio](#the-trio): two AIs settle the plan before work starts, six-part work orders, two acceptance levels, a circuit breaker after 2 send-backs |
| Progress card | While a command is still running, it says so |
| Windows hooks | Child scripts are always started in UTF-8 mode |
| Codex sub-agents | Sub-agents still running when a turn ends are kept, and the session is woken to collect their results |
| Installers | None. The kit installs the bothouse release, and the three fixes (progress card, Windows hooks, Codex sub-agents) need a [build from source](#building-from-source) |
| Updates | Personal upkeep, as needed |

## Coming next

These are in development and under review as draft pull requests ([#1](https://github.com/wcy-wcy1/discord-ai-team/pull/1), [#2](https://github.com/wcy-wcy1/discord-ai-team/pull/2), [#3](https://github.com/wcy-wcy1/discord-ai-team/pull/3)). They count as available only after they are merged:

- **Receipts for dispatched work.** Who took it, whether it has started and whether it is done, all on the original card.
- **No messages lost on reconnect.** After a start or a reconnect, missed messages are collected and de-duplicated.
- **Session handoff.** A new session starts with the goal, the constraints and the to-do list, so you do not have to explain again.
- **Team health check.** One direct message shows the health of the whole team, and you can look up what happened to a given message.
- **Where each turn spends its time.** Queueing, startup, first output, tools, approvals and sending are all timed.
- **Steadier startup.** The proxy is probed before login, and gateway status is shown separately from model status.
- **Upgrades with verification and rollback**, plus queueing while busy and approval buttons.

## Building from source

The three program fixes are included only if you build the program yourself. It lives in `bridge/` and is written in Go. You need Go (see `bridge/go.mod` for the version), Node.js and pnpm.

```sh
cd bridge
make build VERSION=v0.1.111    # builds the dashboard and the bundled packages, then compiles bothouse
./bothouse --version
```

The version normally comes from the git tag. A shallow clone has no tags, so pass `VERSION`, or the build reports `dev`. Where `make` is not available, such as on Windows, run the steps of the `build` target in `bridge/Makefile` by hand. [`docs/dashboard-source-build.md`](https://github.com/wcy-wcy1/discord-ai-team/blob/v5-pure-discord-v0.1.111/docs/dashboard-source-build.md) covers the dashboard build.

## Branches

<details>
<summary><b>What each branch is for</b></summary>

| Branch | Baseline | Contents |
| --- | --- | --- |
| [`v5-pure-discord-v0.1.111`](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111) | official v0.1.111 | **In use.** The Discord-only kit, the persona library and the three program fixes. |
| `opt/batch1`, `opt/batch2`, `opt/batch3` | the row above | Three batches of improvements in development, draft pull requests #1 to #3. |
| `v5-pure-discord` | official v0.1.89 | The first version of the Discord-only kit. |
| `v4-t3-desk-panel` | official v0.1.89 | Earlier two-host setup: pixel desk panel, dashboard proxy, dispatch mode controls, two-host smart routing. |
| `v3-tailscale-lobby` | official v0.1.89 | Earlier two-host setup: a Windows lobby reached directly over Tailscale. |
| `v2-discord-relay` | official v0.1.89 | Earlier two-host setup: a Discord relay added to the Windows lobby. |
| `v1-ssh-lobby` | official v0.1.89 | Earlier two-host setup: a Windows lobby reached through an SSH tunnel. |
| `main` | official v0.1.89 | Archive. Official v0.1.89 plus deployment notes for the two-host Windows lobby (`deploy/windows-team/`). |

Branches v1 to v4 are approaches tried along the way. They are kept for reference and are no longer updated.

</details>

## Origin and license

- This repository is based on [zuiho-kai/bothouse](https://github.com/zuiho-kai/bothouse). Upstream copyright belongs to zuiho-kai and the bothouse contributors. `bridge/` also contains code from [chenhg5/cc-connect](https://github.com/chenhg5/cc-connect) (MIT). This repository would not exist without their work.
- This repository keeps the upstream license, [Apache-2.0](LICENSE). [NOTICE](NOTICE), [LICENSING.md](LICENSING.md), [SOURCE_ORIGINS.md](SOURCE_ORIGINS.md) and [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md) describe where each part comes from and how it is licensed. Those files are kept unchanged.
- The built-in personas and avatars come from upstream, and the logos in the brand avatars are trademarks of their owners. The [persona library notes](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111/deploy/personas) describe their sources and processing. The chibi avatars in the pictures on this page and in the team protocol also come from upstream's built-in avatars; upstream names [hunmer/aboutme-pets](https://github.com/hunmer/aboutme-pets) as the reference source.
- This repository is not affiliated with the upstream project and does not speak for it. Report problems with the program itself to the [official repository](https://github.com/zuiho-kai/bothouse/issues). For problems with the kit or the changes made here, open an issue in this repository.
