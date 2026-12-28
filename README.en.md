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
  <img src="https://img.shields.io/badge/based%20on-bothouse%20v0.1.89-6d5cf0?style=flat-square" alt="based on bothouse v0.1.89">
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
  <a href="#public-archive">Public archive</a> ·
  <a href="#building-from-source">Build from source</a>
</p>

<p align="center">
  <b>Three AIs, one team that checks itself. Mention them in your channel and they start working on your computer.</b>
</p>

Turn Claude Code, Codex and Gemini CLI into three teammates living in one Discord server. Give one of them a task in a sentence, and it reads logs, edits code and runs tests on your own computer, then posts the result back in the channel. The signature is [the trio](#the-trio): a lead, a builder and an advisor that settle the plan first, then build, then have someone else check. No web lobby, no tunnelling, no second machine: one person, a whole AI dev team.

> This is an unofficial personal build maintained by [wcy-wcy1](https://github.com/wcy-wcy1), refined on top of the open-source project [bothouse](https://github.com/zuiho-kai/bothouse). For the official version, go to [zuiho-kai/bothouse](https://github.com/zuiho-kai/bothouse).
>
> **Public archive.** `main` is the only public branch. It contains the bothouse v0.1.89 source, our team protocol and Windows deployment notes. Start with the [Discord setup guide](#three-steps-to-start) or [build this snapshot](#building-from-source).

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

- **Start with one role.** Try one message with a computer, a Discord server you manage and a CLI you have signed in to.
- **Share one CLI across the team.** Three roles can [use the same CLI](docs/single-cli-team.en.md) while keeping separate conversations and personas. Each role needs its own Discord bot.
- **Give each role a clear job.** Copy the [team rules](docs/discord-ai-team/team-protocol.en.md#rules-ready-to-paste) and substitute your own role names. The builder does the work and the advisor checks it independently.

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

**1. Install and open bothouse**

Sign in to a local CLI such as Claude Code, Codex or Gemini CLI. To try the upstream app, download a build for your system from [bothouse releases](https://github.com/zuiho-kai/bothouse/releases) and follow the [installation guide](docs/GETTING_STARTED.md) (in Chinese). The interface may differ from this snapshot. To run the code on `main`, [build from source](#building-from-source) first.

**2. Connect Discord**

Create one bot per role in the [Discord Developer Portal](https://discord.com/developers/applications) and enable **Message Content Intent** for each bot. On first launch, select Discord in the local setup wizard. Enter each bot's token, choose a server and channel, and assign a CLI to each role. If you already have a configuration, open Projects in the dashboard and choose Add project.

Bots can run commands on your computer. For personal use, restrict `allow_from` to your own Discord user ID. Enter tokens only in the local wizard. Keep them out of chat and version control.

**3. Invite the bots and test a mention**

Save the settings, follow the wizard's invitations to add each bot to your server, then restart bothouse when prompted. Mention one bot in the channel and ask “What is your role?” Once it replies, use the [team protocol](docs/discord-ai-team/team-protocol.en.md) to assign the three roles.

If a bot stays silent, check its permissions, owner and invitation in the [Discord guide](docs/platforms/discord.md). The [wizard walkthrough](docs/connect-discord-feishu.md) covers routing for multiple roles. Both guides are in Chinese.

## Public archive

| Goal | Start here |
| --- | --- |
| Set up a Discord team on one computer | [Discord guide](docs/platforms/discord.md) (Chinese) |
| Plan, assign and review work across three roles | [Team protocol](docs/discord-ai-team/team-protocol.en.md) |
| Explore the earlier two-computer Windows lobby | [Deployment notes](deploy/windows-team/README.md) (Chinese) |
| Read or build the public source | [Bridge](bridge/) · [Dashboard build guide](docs/dashboard-source-build.md) |

## Building from source

Use a Unix-like shell with Git, Go 1.25 or later, Node.js, pnpm 10 and Make. On Windows, WSL can build the Linux version. For the upstream Windows binary, see the [installation guide](docs/GETTING_STARTED.md) (Chinese).

```sh
git clone --depth 1 --branch main https://github.com/wcy-wcy1/discord-ai-team.git
cd discord-ai-team/bridge
make build
./bothouse web --check
./bothouse
```

`make build` builds the dashboard and bundled components before compiling bothouse. The `web --check` command verifies that the dashboard is embedded. With no release tags in this archive, the default version string is `dev`. On first launch, [connect Discord](docs/platforms/discord.md).

## Origin and license

- This repository is based on [zuiho-kai/bothouse](https://github.com/zuiho-kai/bothouse). Upstream copyright belongs to zuiho-kai and the bothouse contributors. `bridge/` also contains code from [chenhg5/cc-connect](https://github.com/chenhg5/cc-connect) (MIT). This repository would not exist without their work.
- This repository keeps the upstream license, [Apache-2.0](LICENSE). [NOTICE](NOTICE), [LICENSING.md](LICENSING.md), [SOURCE_ORIGINS.md](SOURCE_ORIGINS.md) and [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md) describe where each part comes from and how it is licensed. Those files are kept unchanged.
- The built-in personas and avatars come from upstream, and the logos in the brand avatars are trademarks of their owners. The chibi avatars in the pictures on this page and in the team protocol also come from upstream's built-in avatars; upstream names [hunmer/aboutme-pets](https://github.com/hunmer/aboutme-pets) as the reference source.
- This repository is not affiliated with the upstream project and does not speak for it. Report problems with the program itself to the [official repository](https://github.com/zuiho-kai/bothouse/issues). For problems with the documentation or changes made here, open an issue in this repository.
