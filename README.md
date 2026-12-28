<p align="center">
  <img src="docs/assets/discord-ai-team/hero-zh.svg" width="100%" alt="discord-ai-team：一台电脑，一个 Discord 服务器，一支随叫随到的 AI 小队">
</p>

<p align="center">
  <b>中文</b> ｜ <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/%E5%9F%BA%E4%BA%8E-bothouse%20v0.1.111-6d5cf0?style=flat-square" alt="基于 bothouse v0.1.111">
  <img src="https://img.shields.io/badge/%E5%85%A5%E5%8F%A3-Discord-2aa198?style=flat-square" alt="入口：Discord">
  <img src="https://img.shields.io/badge/%E7%B3%BB%E7%BB%9F-Windows%20%C2%B7%20macOS-3b4252?style=flat-square" alt="系统：Windows、macOS">
  <img src="https://img.shields.io/badge/license-Apache--2.0-4a7c59?style=flat-square" alt="许可：Apache-2.0">
  <img src="https://img.shields.io/badge/%E9%9D%9E%E5%AE%98%E6%96%B9-%E4%B8%AA%E4%BA%BA%E7%BB%B4%E6%8A%A4-8b8fa3?style=flat-square" alt="非官方，个人维护">
</p>

<p align="center">
  <a href="#为什么用它">为什么用它</a> ·
  <a href="#协作规程">协作规程</a> ·
  <a href="#它怎么运作">它怎么运作</a> ·
  <a href="#三步上手">三步上手</a> ·
  <a href="#和官方版怎么选">和官方版怎么选</a> ·
  <a href="#接下来">接下来</a>
</p>

<p align="center">
  <b>在频道里 @ 一下，AI 就在你的电脑上开工。</b>
</p>

Claude Code、Codex、Gemini CLI 各自是一个 Discord 机器人，住在同一个服务器里。你交代一句话，它们就在你自己的电脑上查日志、改代码、跑测试，做完把结果贴回频道。不用网页大厅，不用内网穿透，不用第二台机器。

> 这是 [wcy-wcy1](https://github.com/wcy-wcy1) 个人维护的非官方版本，在开源项目 [bothouse](https://github.com/zuiho-kai/bothouse) 的基础上打磨而来。官方版本请到 [zuiho-kai/bothouse](https://github.com/zuiho-kai/bothouse)。
>
> 当前在用的代码在 [`v5-pure-discord-v0.1.111`](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111) 分支，`main` 是早期存档。

## 为什么用它

<table>
<tr>
<td width="50%" valign="top">

**一份清单，三条命令**

整支队伍写在一个 `team.toml` 里：谁是谁、用哪个 AI、什么人设。先预演，再应用，三条命令整队就位。换电脑、重装系统，把清单拿过去再跑一遍就回来了。

</td>
<td width="50%" valign="top">

**一台电脑就是全部**

Discord 当入口，活在你自己的电脑上干。调度只在本机，不经过额外的中转服务器，直接用你已经在付费的 AI 订阅，不另外收一分钱。

</td>
</tr>
<tr>
<td width="50%" valign="top">

**坑已经替你填平**

官方 v0.1.111 里三处影响日常使用的问题，这里都修好了：进度卡不再把“命令还在跑”误报成“在等模型”，Windows 钩子不再栽在编码上，Codex 子智能体的活不再半路丢掉。

</td>
<td width="50%" valign="top">

**不锁定，随时回得去**

命令还是 `bothouse`，配置、数据目录、文件格式一个没改。官方文档照样适用，想换回官方版、想跟进官方更新，随时可以。

</td>
</tr>
</table>

还有这些：

- **忙的时候也听得见。** 它干活途中你再发消息不会丢：Claude Code 会把这句话直接插进当前这一轮，其他成员排在后面接着处理。想叫停，@ 它说一声“暂停”。
- **想加机器也简单。** 每台电脑各跑一份，进同一个 Discord 服务器就是一支队伍，电脑之间不需要互相连通。
- **会自己判断该谁回。** 开启 `smart` 模式后，没点名的消息交给本机的小模型分流。Apple Silicon 用 MLX，其他机器用 Ollama，分流不花 API 费用。
- **12 个现成人设和头像。** 清单里填一个 ID 就上岗，也可以换成你自己写的人设和头像。
- **Codex 互不打扰。** 机器人用的 Codex 有独立的配置目录，和你桌面上自己在用的 Codex 会话分开。
- **自带预演、体检和回滚。** `apply --dry-run` 先验 Token 和权限，`doctor` 查代理、路由和模型端点，出了问题有现成的回滚步骤。
- **在 Windows 上天天实战。** 作者自己的队伍每天跑在 Windows 上，上面那些修复就是这么磨出来的。

## 协作规程

**先商量，再动手，换人验收。**

官方 bothouse 已经做到「写的人不验收自己的活」。这里往前再加一步：**中大型的活，开工前先让两个 AI 把方案商量明白**，后面的派活、验收、返工也各有细规矩。这是作者给自己队伍定的规程，整理成了可以直接抄的文档。

三个角色：主脑负责统筹和收口，执行负责动手，参谋负责一起想方案和验收。

| 环节 | 规矩 |
| --- | --- |
| 分道 | 小活走快车道，直接派；中大型任务、排障、选型走标准道，先商量 |
| 共研 | 参谋独立给出方案、替代路线和盲区；主脑逐条写「采纳 / 精简 / 否决 + 理由」，不许照单全收 |
| 定稿 | 商量 3 轮还没结果：可逆的细节由主脑拍板写进 `plan.md`，方向性的交给你定 |
| 派活 | 六段派活单，你提的限制原文照抄，执行人逐条复述之后再开工 |
| 验收 | 参谋独立验收，只验不改，要带实测证据，结论只有「通过」或「打回」 |
| 熔断 | 同一件活连续打回 2 轮就暂停，交给你拍板，不无限返工 |

完整规程和可以直接粘贴的规则文本在[协作规程文档](docs/discord-ai-team/team-protocol.md)里。它是写进机器人规则文件的文字约定，由 AI 自己遵守；交回、放行、打回、暂停用的是 bothouse 自带的命令。

## 它怎么运作

```mermaid
flowchart TD
    you(["你"]) -- "@成员 交代一句话" --> dc["Discord 服务器"]
    dc <-->|"消息、进度卡、结果"| bh["你电脑上的 bothouse"]
    bh --> cc["Claude Code"]
    bh --> cx["Codex"]
    bh --> gm["Gemini CLI"]
```

1. 每个 AI 是一个独立的 Discord 机器人，有自己的名字、头像和人设。
2. 你在频道里 @ 它，消息到达你电脑上的 bothouse，再交给对应的命令行工具。
3. 干活过程以进度卡的形式回到频道，做完贴结果。

程序本体就是 bothouse，官方文档里讲的能力和用法在这里同样适用。

## 三步上手

先备好三样东西：Python 3.11 或更新版本；要用的命令行工具已经装好并登录（Claude Code、Codex、Gemini CLI，用哪个装哪个）；在 Discord Developer Portal 给每个角色建一个应用和 Bot，打开 Message Content Intent 和 Server Members Intent，记下各自的 Token。

**第 1 步：取代码**

```sh
git clone --depth 1 -b v5-pure-discord-v0.1.111 https://github.com/wcy-wcy1/discord-ai-team.git
cd discord-ai-team
```

**第 2 步：写清单**

Windows 在 PowerShell 里运行，macOS 的命令见下面的折叠块。

```powershell
.\deploy\pure-discord\windows\Install-PureDiscord.ps1
python .\deploy\pure-discord\setup_discord.py init-manifest
$team = Join-Path $HOME '.bothouse\pure-discord\team.toml'
notepad $team
```

整支队伍就是这么一份文件：

```toml
[discord]
guild_id   = "<你的服务器 ID>"
allow_from = "<你的 Discord 用户 ID>"   # 只听你一个人的指令

[gate]
enabled = true
mode    = "addressed"                    # 换成 "smart"，没点名的消息由本机小模型分流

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

**第 3 步：应用，然后 @ 它**

```powershell
python .\deploy\pure-discord\setup_discord.py apply $team --dry-run   # 先预演
python .\deploy\pure-discord\setup_discord.py apply $team             # 再应用，会给出邀请链接
```

打开邀请链接把机器人加进服务器，再运行一次 `apply`。示例里的 Codex 角色要先用它自己的配置目录登录一次，命令见套件说明。最后运行 `bothouse daemon install` 启动后台服务，到 Discord 里 @ 它发第一条消息。

<details>
<summary><b>macOS 的命令</b></summary>

```bash
bash deploy/pure-discord/mac/install-bothouse-mac.sh
export PATH="$HOME/.local/bin:$PATH"
python3 deploy/pure-discord/setup_discord.py init-manifest
team="$HOME/.bothouse/pure-discord/team.toml"    # 先打开它，填服务器 ID 和每个机器人的 Token
python3 deploy/pure-discord/setup_discord.py apply "$team" --dry-run
python3 deploy/pure-discord/setup_discord.py apply "$team"
```

后面的邀请、登录和启动步骤与 Windows 相同。

</details>

完整步骤见[套件说明](https://github.com/wcy-wcy1/discord-ai-team/blob/v5-pure-discord-v0.1.111/deploy/pure-discord/README.md)：smart 模式怎么开、出了问题怎么诊断、怎么回滚，都在里面。

## 和官方版怎么选

官方 bothouse 功能最全、更新最快，是这个仓库的地基。discord-ai-team 只挑其中一种用法做深：**一台电脑上的 Discord 小队**。

| | 官方 bothouse（v0.1.111） | discord-ai-team |
| --- | --- | --- |
| 定位 | 多平台，大而全：内置频道页、Discord、飞书、QQ、DSH | 小而专：只做 Discord 单机 |
| 接入 Discord | 把一句话交给本机 AI 助手，由它照说明逐步配置 | 一份 `team.toml` 加三条命令，可预演、可体检 |
| 协作规矩 | 自带团队规矩：大活交给工作区，写的人不验收自己的活 | 在这之上多一份[协作规程](#协作规程)：开工前两个 AI 先商量方案，六段派活单，验收分两级，打回 2 轮熔断 |
| 进度卡 | 用新版 Claude Code 时，命令没跑完可能显示“在等模型” | 如实显示“命令还在跑” |
| Windows 钩子 | 在 Windows 上处理中文内容时，子脚本可能因系统默认编码出错 | 统一以 UTF-8 启动 |
| Codex 子智能体 | 用新版 Codex 时，一轮结束后还在跑的子智能体会被一起关掉 | 进程保留，做完再叫醒会话收结果 |
| 安装包 | 有，持续发布 | 没有。套件装的是官方发布版，上面三处修复要[从源码编译](#从源码编译) |
| 更新 | 很快 | 个人维护，按需跟进 |

- **选官方版**：要飞书、QQ 或内置频道页，要图形向导和安装包，要第一时间用上新功能。
- **选这里**：只用 Discord，只有一台电脑，想用一份文件把队伍配好，想要一套现成的「先商量再动手」的协作规矩，或者正好被上面三个问题绊住。

## 接下来

下面这些正在开发，已经进入审查（草稿合并请求 [#1](https://github.com/wcy-wcy1/discord-ai-team/pull/1)、[#2](https://github.com/wcy-wcy1/discord-ai-team/pull/2)、[#3](https://github.com/wcy-wcy1/discord-ai-team/pull/3)），合并之后才算可用：

- **派单有回执。** 谁接了、开工没有、做完没有，在原来那张卡片上一目了然。
- **重连不丢消息。** 启动和断线重连之后，自动补收错过的消息并去重。
- **会话交接。** 换新会话时带上目标、约束和待办，不用重新交代。
- **团队体检。** 私信一句就能看全队的健康状况，还能查某条消息后来是怎么处理的。
- **每一轮花在哪。** 排队、启动、首次输出、工具、审批、发送，各用了多久都记下来。
- **启动更稳。** 登录前先探测代理，网关状态和模型状态分开显示。
- **升级带校验和回滚**，以及忙时排队和审批按钮。

## 从源码编译

想用上对程序本身的三处修复，需要自己编译。程序本体在 `bridge/`，用 Go 写成，需要 Go（版本见 `bridge/go.mod`）、Node.js 和 pnpm。

```sh
cd bridge
make build VERSION=v0.1.111    # 先生成管理面板和随附的包，再编译出 bothouse
./bothouse --version
```

版本号默认取自 git 标签。只取一层的克隆没有标签，所以要用 `VERSION` 指定，否则会显示成 `dev`。没有 `make` 的环境（比如 Windows）可以照 `bridge/Makefile` 里 `build` 目标的几步手动执行，面板的构建细节见 [`docs/dashboard-source-build.md`](https://github.com/wcy-wcy1/discord-ai-team/blob/v5-pure-discord-v0.1.111/docs/dashboard-source-build.md)。

## 分支

<details>
<summary><b>各分支是干什么的</b></summary>

| 分支 | 基线 | 内容 |
| --- | --- | --- |
| [`v5-pure-discord-v0.1.111`](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111) | 官方 v0.1.111 | **当前在用。** 纯 Discord 套件、角色库和三处程序修复。 |
| `opt/batch1`、`opt/batch2`、`opt/batch3` | 上一行 | 开发中的三批优化，对应草稿合并请求 #1 到 #3。 |
| `v5-pure-discord` | 官方 v0.1.89 | 纯 Discord 套件的第一版。 |
| `v4-t3-desk-panel` | 官方 v0.1.89 | 早期的双机方案：像素工位面板、管理面板代理、派单模式开关、双机智能路由。 |
| `v3-tailscale-lobby` | 官方 v0.1.89 | 早期的双机方案：用 Tailscale 直连的 Windows 大厅。 |
| `v2-discord-relay` | 官方 v0.1.89 | 早期的双机方案：给 Windows 大厅加上 Discord 中继。 |
| `v1-ssh-lobby` | 官方 v0.1.89 | 早期的双机方案：用 SSH 隧道连接的 Windows 大厅。 |
| `main` | 官方 v0.1.89 | 存档。官方 v0.1.89 加上双机 Windows 大厅的部署说明（`deploy/windows-team/`）。 |

v1 到 v4 是一路试过来的方案，留着备查，不再更新。

</details>

## 来源与许可

- 本仓库基于 [zuiho-kai/bothouse](https://github.com/zuiho-kai/bothouse) 修改，上游版权归 zuiho-kai 和 bothouse 贡献者所有。`bridge/` 里还包含来自 [chenhg5/cc-connect](https://github.com/chenhg5/cc-connect) 的代码（MIT）。没有他们的工作就没有这个仓库。
- 本仓库沿用上游的许可：[Apache-2.0](LICENSE)。各部分的来源和许可边界见 [NOTICE](NOTICE)、[LICENSING.md](LICENSING.md)、[SOURCE_ORIGINS.md](SOURCE_ORIGINS.md) 和 [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md)，这些文件原样保留。
- 内置角色的人设和头像来自上游，品牌徽标头像里的标志是各自所有者的商标。来源和处理方式见[角色库里的说明](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111/deploy/personas)。
- 本仓库与上游项目没有隶属关系，也不代表上游。程序本体的问题请到[官方仓库](https://github.com/zuiho-kai/bothouse/issues)反馈；套件或这里的改动有问题，在本仓库提 Issue。
