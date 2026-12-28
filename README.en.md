# discord-ai-team

[中文](README.md) ｜ **English**

One computer, one Discord server, one small AI team. Claude Code, Codex and Gemini CLI each run as their own Discord bot. Mention one in a channel and it starts working on that computer. Setup is done from the command line, with no web lobby and no Tailscale.

> **This is not the official repository.** It is a personal build maintained by [wcy-wcy1](https://github.com/wcy-wcy1), based on the open-source project [bothouse](https://github.com/zuiho-kai/bothouse). Official releases, documentation and community live there. This repository holds my own deployment kit and changes.

> **The code in use is on the [`v5-pure-discord-v0.1.111`](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111) branch.** The `main` branch you are looking at is an early archive. See [Branches](#branches).

## What is here

**A single-machine, Discord-only deployment kit** ([`deploy/pure-discord/`](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111/deploy/pure-discord))

- One installer script for macOS and one for Windows.
- A single manifest, `team.toml`, describes the whole team. `setup_discord.py` applies it: `init-manifest` creates the manifest, `apply` writes the configuration and prints invite links, `doctor` runs diagnostics, and `personas` and `set-avatars` manage personas and avatars. The script uses only the Python standard library and needs Python 3.11 or later.
- Two routing modes. `addressed` handles mentions, replies and explicit names. `smart` also passes unaddressed messages to a small local model that decides who should answer, through MLX on Apple Silicon or through the bundled compatibility shim for Ollama.
- Codex roles use their own configuration directory, separate from your desktop Codex sessions.

**A persona library** ([`deploy/personas/`](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111/deploy/personas))

Prompts and avatars for 12 built-in personas, collected from upstream. Put a persona ID in the manifest, or point to your own prompt file and avatar.

**Changes to the program itself** (`bridge/`, Go)

- Progress card: while a command is still running, the card says so, where it used to say it was waiting for the model.
- Windows: child hook scripts start in UTF-8 mode and no longer fail on the system default encoding.
- Codex: the bridge recognises the sub-agent events of recent Codex versions. If a turn ends while sub-agents are still running, the process is kept, and the session is woken to collect their results when they finish.
- The About page no longer carries promotional product notes and comparisons.

**In progress**

Three batches of usability work are under review as draft pull requests ([#1](https://github.com/wcy-wcy1/discord-ai-team/pull/1), [#2](https://github.com/wcy-wcy1/discord-ai-team/pull/2), [#3](https://github.com/wcy-wcy1/discord-ai-team/pull/3)). They cover role status and runtime diagnostics, dispatch receipts, catching up on messages after a start or reconnect, and session handoff. None of them is merged yet.

## How this relates to the official version

- The baseline is official v0.1.111. The command name (`bothouse`), the configuration directory and the file formats are unchanged.
- This repository publishes no installers. When the kit's installer script cannot find `bothouse` on the computer, it installs the **official release**. The program changes listed above are included only if you [build from source](#building-from-source).
- The changes are mostly about single-machine Discord use. Code for other platforms, such as Feishu and QQ, is left as it is.
- Report problems with the program itself to the [official repository](https://github.com/zuiho-kai/bothouse/issues). For problems with the kit or the changes made here, open an issue in this repository.

## Quick start

You need three things first:

- Python 3.11 or later.
- The command-line tools you plan to use, installed and signed in: Claude Code, Codex, Gemini CLI.
- One Discord application and bot per role, created in the Discord Developer Portal with Message Content Intent and Server Members Intent turned on. Keep each bot's token.

Get the code. The repository is large, so a shallow clone is enough:

```sh
git clone --depth 1 -b v5-pure-discord-v0.1.111 https://github.com/wcy-wcy1/discord-ai-team.git
cd discord-ai-team
```

On Windows, in PowerShell:

```powershell
.\deploy\pure-discord\windows\Install-PureDiscord.ps1
python .\deploy\pure-discord\setup_discord.py init-manifest
$team = Join-Path $HOME '.bothouse\pure-discord\team.toml'
notepad $team    # fill in the server ID and each bot's token
python .\deploy\pure-discord\setup_discord.py apply $team --dry-run
python .\deploy\pure-discord\setup_discord.py apply $team
```

On macOS:

```bash
bash deploy/pure-discord/mac/install-bothouse-mac.sh
export PATH="$HOME/.local/bin:$PATH"
python3 deploy/pure-discord/setup_discord.py init-manifest
team="$HOME/.bothouse/pure-discord/team.toml"    # open it first and fill in the server ID and each bot's token
python3 deploy/pure-discord/setup_discord.py apply "$team" --dry-run
python3 deploy/pure-discord/setup_discord.py apply "$team"
```

The last three steps are the same on both systems:

1. Open the invite links that `apply` prints, add the bots to your server, then run `apply` once more.
2. The Codex role in the sample manifest has to sign in once with its own configuration directory. The kit guide has the command.
3. Run `bothouse daemon install` to start the background service, then mention a bot in Discord.

The [kit guide](https://github.com/wcy-wcy1/discord-ai-team/blob/v5-pure-discord-v0.1.111/deploy/pure-discord/README.md) (in Chinese) has the full steps, including smart mode, diagnostics and rollback.

## Building from source

The program lives in `bridge/` and is written in Go. You need Go (see `bridge/go.mod` for the version), Node.js and pnpm.

```sh
cd bridge
make build VERSION=v0.1.111    # builds the dashboard and the bundled packages, then compiles bothouse
./bothouse --version
```

The version normally comes from the git tag. A shallow clone like the one above has no tags, so pass `VERSION`, or the build reports `dev`.

Where `make` is not available, such as on Windows, run the steps of the `build` target in `bridge/Makefile` by hand. [`docs/dashboard-source-build.md`](https://github.com/wcy-wcy1/discord-ai-team/blob/v5-pure-discord-v0.1.111/docs/dashboard-source-build.md) covers the dashboard build.

## Branches

| Branch | Baseline | Contents |
| --- | --- | --- |
| [`v5-pure-discord-v0.1.111`](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111) | official v0.1.111 | **In use.** The Discord-only kit, the persona library and the program changes listed above. |
| `opt/batch1`, `opt/batch2`, `opt/batch3` | the row above | The three batches of usability work in progress, draft pull requests #1 to #3. |
| `v5-pure-discord` | official v0.1.89 | The first version of the Discord-only kit. |
| `v4-t3-desk-panel` | official v0.1.89 | Earlier two-host setup: pixel desk panel, dashboard proxy, dispatch mode controls, two-host smart routing. |
| `v3-tailscale-lobby` | official v0.1.89 | Earlier two-host setup: a Windows lobby reached directly over Tailscale. |
| `v2-discord-relay` | official v0.1.89 | Earlier two-host setup: a Discord relay added to the Windows lobby. |
| `v1-ssh-lobby` | official v0.1.89 | Earlier two-host setup: a Windows lobby reached through an SSH tunnel. |
| `main` | official v0.1.89 | Archive. Official v0.1.89 plus deployment notes for the two-host Windows lobby (`deploy/windows-team/`). |

Branches v1 to v4 are approaches tried along the way. They are kept for reference and are no longer updated.

## Origin and license

- This repository is based on [zuiho-kai/bothouse](https://github.com/zuiho-kai/bothouse). Upstream copyright belongs to zuiho-kai and the bothouse contributors. `bridge/` also contains code from [chenhg5/cc-connect](https://github.com/chenhg5/cc-connect) (MIT).
- This repository keeps the upstream license, [Apache-2.0](LICENSE). [NOTICE](NOTICE), [LICENSING.md](LICENSING.md), [SOURCE_ORIGINS.md](SOURCE_ORIGINS.md) and [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md) describe where each part comes from and how it is licensed. Those files are kept unchanged.
- The built-in personas and avatars come from upstream, and the logos in the brand avatars are trademarks of their owners. The [persona library notes](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111/deploy/personas) describe their sources and processing.
- This repository is not affiliated with the upstream project and does not speak for it.
