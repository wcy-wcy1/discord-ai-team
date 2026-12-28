# discord-ai-team

**中文** ｜ [English](README.en.md)

一台电脑、一个 Discord 服务器，带一支 AI 小队：Claude Code、Codex、Gemini CLI 各自是一个独立的 Discord 机器人，你在频道里 @ 谁，谁就在这台电脑上开工。全程用命令行配置，不需要网页大厅，也不需要 Tailscale。

> **这不是官方仓库。** 这是 [wcy-wcy1](https://github.com/wcy-wcy1) 个人维护的版本，在开源项目 [bothouse](https://github.com/zuiho-kai/bothouse) 的基础上修改。官方的发布包、文档和社区都在那边，这里只放我自己的部署方式和改动。

> **当前在用的代码在 [`v5-pure-discord-v0.1.111`](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111) 分支。** 你现在看到的 `main` 是早期存档，各分支的用途见[分支](#分支)。

## 这里有什么

**纯 Discord 单机部署套件**（[`deploy/pure-discord/`](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111/deploy/pure-discord)）

- macOS 和 Windows 各有一个安装脚本。
- 用一份清单 `team.toml` 描述整支队伍，由 `setup_discord.py` 落地：`init-manifest` 生成清单，`apply` 写入配置并给出邀请链接，`doctor` 做诊断，`personas` 和 `set-avatars` 管人设与头像。脚本只用 Python 标准库，需要 Python 3.11 或更新版本。
- 两种路由方式。`addressed` 只处理 @、回复和点名；`smart` 把没点名的消息交给本机的小模型判断该谁回，可以接 Apple Silicon 上的 MLX，也可以通过自带的兼容层接 Ollama。
- Codex 角色使用独立的配置目录，和你桌面上的 Codex 会话互不干扰。

**角色库**（[`deploy/personas/`](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111/deploy/personas)）

12 个内置角色的人设提示词和头像，整理自上游。清单里填角色 ID 就能用，也可以换成自己的人设文件和头像。

**对程序本身的修改**（`bridge/`，Go）

- 进度卡：命令还没跑完时显示“命令还在跑”，不再误报成“在等模型”。
- Windows：钩子的子脚本统一以 UTF-8 模式启动，不再因为系统默认编码出错。
- Codex：认得新版 Codex 的子智能体事件。一轮结束时如果还有子智能体在跑，进程会保留，等它们做完再叫醒会话收结果。
- “关于”页去掉了宣传性的产品介绍和对比。

**进行中**

三批体验优化目前以草稿合并请求的形式在审查（[#1](https://github.com/wcy-wcy1/discord-ai-team/pull/1)、[#2](https://github.com/wcy-wcy1/discord-ai-team/pull/2)、[#3](https://github.com/wcy-wcy1/discord-ai-team/pull/3)），内容包括角色状态与运行诊断、派单回执、启动和重连后的消息补收、会话交接等。还没有合并。

## 和官方版本的关系

- 基线是官方 v0.1.111。命令名（`bothouse`）、配置目录和文件格式都没有改，和官方保持一致。
- 这里不发布安装包。套件的安装脚本在电脑上找不到 `bothouse` 时，装的是**官方发布版**；上面“对程序本身的修改”要自己[从源码编译](#从源码编译)才会包含。
- 改动主要围绕 Discord 单机用法。飞书、QQ 等其他平台的代码原样保留。
- 程序本体的问题请到[官方仓库](https://github.com/zuiho-kai/bothouse/issues)反馈；套件或这里的改动有问题，可以在本仓库提 Issue。

## 快速开始

先准备好三样东西：

- Python 3.11 或更新版本。
- 要用的命令行工具已经装好并登录：Claude Code、Codex、Gemini CLI，用哪个装哪个。
- 在 Discord Developer Portal 给每个角色建一个应用和 Bot，打开 Message Content Intent 和 Server Members Intent，记下各自的 Token。

取代码。仓库比较大，只取最新一层就够了：

```sh
git clone --depth 1 -b v5-pure-discord-v0.1.111 https://github.com/wcy-wcy1/discord-ai-team.git
cd discord-ai-team
```

Windows，在 PowerShell 里运行：

```powershell
.\deploy\pure-discord\windows\Install-PureDiscord.ps1
python .\deploy\pure-discord\setup_discord.py init-manifest
$team = Join-Path $HOME '.bothouse\pure-discord\team.toml'
notepad $team    # 填服务器 ID 和每个机器人的 Token
python .\deploy\pure-discord\setup_discord.py apply $team --dry-run
python .\deploy\pure-discord\setup_discord.py apply $team
```

macOS：

```bash
bash deploy/pure-discord/mac/install-bothouse-mac.sh
export PATH="$HOME/.local/bin:$PATH"
python3 deploy/pure-discord/setup_discord.py init-manifest
team="$HOME/.bothouse/pure-discord/team.toml"    # 先打开它，填服务器 ID 和每个机器人的 Token
python3 deploy/pure-discord/setup_discord.py apply "$team" --dry-run
python3 deploy/pure-discord/setup_discord.py apply "$team"
```

接下来三步，两个系统一样：

1. 打开 `apply` 输出里的邀请链接，把机器人加进服务器，再运行一次 `apply`。
2. 示例清单里的 Codex 角色要先用它自己的配置目录登录一次，命令见套件说明。
3. 运行 `bothouse daemon install` 启动后台服务，然后在 Discord 里 @ 机器人发第一条消息。

完整步骤见[套件说明](https://github.com/wcy-wcy1/discord-ai-team/blob/v5-pure-discord-v0.1.111/deploy/pure-discord/README.md)，包括 smart 模式怎么开、出了问题怎么诊断、怎么回滚。

## 从源码编译

程序本体在 `bridge/`，用 Go 写成。需要 Go（版本见 `bridge/go.mod`）、Node.js 和 pnpm。

```sh
cd bridge
make build VERSION=v0.1.111    # 先生成管理面板和随附的包，再编译出 bothouse
./bothouse --version
```

版本号默认取自 git 标签。上面那样只取一层的克隆没有标签，所以要用 `VERSION` 指定，否则会显示成 `dev`。

没有 `make` 的环境（比如 Windows）可以照 `bridge/Makefile` 里 `build` 目标的几步手动执行。面板的构建细节见 [`docs/dashboard-source-build.md`](https://github.com/wcy-wcy1/discord-ai-team/blob/v5-pure-discord-v0.1.111/docs/dashboard-source-build.md)。

## 分支

| 分支 | 基线 | 内容 |
| --- | --- | --- |
| [`v5-pure-discord-v0.1.111`](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111) | 官方 v0.1.111 | **当前在用。** 纯 Discord 套件、角色库和上面列的程序修改。 |
| `opt/batch1`、`opt/batch2`、`opt/batch3` | 上一行 | 进行中的三批体验优化，对应草稿合并请求 #1 到 #3。 |
| `v5-pure-discord` | 官方 v0.1.89 | 纯 Discord 套件的第一版。 |
| `v4-t3-desk-panel` | 官方 v0.1.89 | 早期的双机方案：像素工位面板、管理面板代理、派单模式开关、双机智能路由。 |
| `v3-tailscale-lobby` | 官方 v0.1.89 | 早期的双机方案：用 Tailscale 直连的 Windows 大厅。 |
| `v2-discord-relay` | 官方 v0.1.89 | 早期的双机方案：给 Windows 大厅加上 Discord 中继。 |
| `v1-ssh-lobby` | 官方 v0.1.89 | 早期的双机方案：用 SSH 隧道连接的 Windows 大厅。 |
| `main` | 官方 v0.1.89 | 存档。官方 v0.1.89 加上双机 Windows 大厅的部署说明（`deploy/windows-team/`）。 |

v1 到 v4 是一路试过来的方案，留着备查，不再更新。

## 来源与许可

- 本仓库基于 [zuiho-kai/bothouse](https://github.com/zuiho-kai/bothouse) 修改，上游版权归 zuiho-kai 和 bothouse 贡献者所有。`bridge/` 里还包含来自 [chenhg5/cc-connect](https://github.com/chenhg5/cc-connect) 的代码（MIT）。
- 本仓库沿用上游的许可：[Apache-2.0](LICENSE)。各部分的来源和许可边界见 [NOTICE](NOTICE)、[LICENSING.md](LICENSING.md)、[SOURCE_ORIGINS.md](SOURCE_ORIGINS.md) 和 [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md)，这些文件原样保留。
- 内置角色的人设和头像来自上游，品牌徽标头像里的标志是各自所有者的商标。来源和处理方式见[角色库里的说明](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111/deploy/personas)。
- 本仓库与上游项目没有隶属关系，也不代表上游。
