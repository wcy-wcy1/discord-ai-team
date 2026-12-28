<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/discord-ai-team/hero-zh-dark.svg">
    <img src="docs/assets/discord-ai-team/hero-zh-light.svg" width="100%" alt="discord-ai-team：一台电脑，一个 Discord 服务器，一支随叫随到的 AI 小队。图中是三个角色的 Q 版头像：橘（Claude Code）、龙娘（Codex）、彩虹猫（Gemini）。">
  </picture>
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
  <a href="#铁三角">铁三角</a> ·
  <a href="#为什么用它">为什么用它</a> ·
  <a href="#它怎么运作">它怎么运作</a> ·
  <a href="#三步上手">三步上手</a> ·
  <a href="#这个版本改了什么">改了什么</a> ·
  <a href="#接下来">接下来</a>
</p>

<p align="center">
  <b>三个 AI，一个铁三角：在频道里 @ 一下，它们就在你的电脑上开工。</b>
</p>

把 Claude Code、Codex、Gemini CLI 变成住在同一个 Discord 服务器里的三个队友。你交代一句话，它们就在你自己的电脑上查日志、改代码、跑测试，做完把结果贴回频道。招牌是[铁三角](#铁三角)：主脑、执行、参谋三个角色先商量方案，再动手，换人验收。不用网页大厅，不用内网穿透，不用第二台机器：一个人，也能带一支 AI 研发小队。

> 这是 [wcy-wcy1](https://github.com/wcy-wcy1) 个人维护的非官方版本，在开源项目 [bothouse](https://github.com/zuiho-kai/bothouse) 的基础上打磨而来。官方版本请到 [zuiho-kai/bothouse](https://github.com/zuiho-kai/bothouse)。
>
> 当前在用的代码在 [`v5-pure-discord-v0.1.111`](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111) 分支，`main` 是早期存档。

## 铁三角

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/discord-ai-team/trio-zh-dark.svg">
    <img src="docs/assets/discord-ai-team/trio-zh-light.svg" width="100%" alt="铁三角：三个 AI 怎么配合：三角形的三个角是三个角色：橘（主脑，Claude Code）负责统筹、拆活、派活和最后收口；彩虹猫（参谋，Gemini）负责开工前一起想方案、做完后独立验收；龙娘（执行，Codex）负责写代码和脚本、出成品、跑构建和测试。三条边：1 主脑和参谋先商量方案，参谋独立出方案，主脑逐条写取舍；2 主脑用六段派活单把活派给执行，你的限制原文照抄；3 执行做完，由参谋换人验收，只验不改、带证据，打回就返工再验。你在中间，向主脑交代，由主脑收口；方向上 3 轮谈不拢，或连续打回 2 轮，它们就停下来请你拍板。">
  </picture>
</p>

**一个 AI 自己想、自己做、自己说“做好了”，最容易出岔子。** discord-ai-team 的招牌，是让三个 AI 互相制衡：主脑想清楚再派，执行只管干到位，参谋专门挑毛病。谁也不单打独斗，谁也不给自己打分。

- **① 先商量方案。** 中大型的活，开工前主脑先把思路交给参谋。参谋独立拿出自己的方案、替代路线和盲区，主脑逐条写明「采纳 / 精简 / 否决 + 理由」，不许照单全收。
- **② 再派活动手。** 六段派活单，你提的限制原文照抄。执行先逐条复述，再开工，做完自检再交回。
- **③ 换人来验收。** 做的人不验收自己的活。参谋只验不改，要带实测证据，结论只有「通过」或「打回」，打回就返工再验。

你交代一句，等着收结果。方向上 3 轮谈不拢，或者同一件活连续打回 2 轮，它们就停下来请你拍板：不无限扯皮，也不无限返工。也不是每件事都走全套，小改动走快车道，直接派给执行。

一件活从头到尾这样走：

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/discord-ai-team/flow-zh-dark.svg">
    <img src="docs/assets/discord-ai-team/flow-zh-light.svg" width="100%" alt="协作规程：先商量，再动手，换人验收：五步：1 主脑先分道，小活直接派，大活先商量；2 主脑和参谋在开工前把方案谈明白，定稿写进 plan.md；3 执行先复述你的限制，做完自检再交回；4 参谋独立验收，只验不改，带实测证据，结论是通过或打回；5 主脑收口，汇总结果回给你。打回就返工再验，连续打回 2 轮就暂停，交给你拍板。图中头像是作者队伍里的三个角色：橘（主脑，Claude Code）、龙娘（执行，Codex）、彩虹猫（参谋，Gemini）。">
  </picture>
</p>

<details>
<summary><b>文字版：每个环节的规矩</b></summary>

| 环节 | 规矩 |
| --- | --- |
| 分道 | 小活走快车道，直接派；中大型任务、排障、选型走标准道，先商量 |
| 共研 | 参谋独立给出方案、替代路线和盲区；主脑逐条写「采纳 / 精简 / 否决 + 理由」，不许照单全收 |
| 定稿 | 商量 3 轮还没结果：可逆的细节由主脑拍板写进 `plan.md`，方向性的交给你定 |
| 派活 | 六段派活单，你提的限制原文照抄，执行人逐条复述之后再开工 |
| 验收 | 参谋独立验收，只验不改，要带实测证据，结论只有「通过」或「打回」 |
| 熔断 | 同一件活连续打回 2 轮就暂停，交给你拍板，不无限返工 |

</details>

这套打法站在 bothouse 的肩膀上：「写的人不验收自己的活」，还有交回、放行、打回、暂停这些命令，都是 bothouse 自带的。这里加的是两头：开工前两个 AI 先把方案商量明白，开工后派活、验收、返工各有细规矩。它是写进机器人规则文件的文字约定，由 AI 自己遵守，不是程序里的开关。

完整规程和可以直接粘贴的规则文本在[协作规程文档](docs/discord-ai-team/team-protocol.md)里。这是作者给自己队伍定的规矩，可以直接抄走再改。

## 为什么用它

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/discord-ai-team/why-zh-dark.svg">
    <img src="docs/assets/discord-ai-team/why-zh-light.svg" width="100%" alt="为什么用 discord-ai-team：四个理由：一份 team.toml 清单加三条命令配好整队；一台电脑就是全部，调度只在本机；基于 bothouse v0.1.111 修了三处日常使用的问题（需从源码编译）；不锁定，命令和配置都没改，随时回得去。">
  </picture>
</p>

图里的四点，用文字再说一遍：一份 `team.toml` 加三条命令配好整队；调度只在本机，不经过额外的中转服务器；在 bothouse v0.1.111 的基础上修了三处影响日常使用的问题（要[从源码编译](#从源码编译)才用得上）；命令、配置、数据目录都没改，随时能换回原版。

还有这些：

- **忙的时候也听得见。** 它干活途中你再发消息不会丢：Claude Code 会把这句话直接插进当前这一轮，其他成员排在后面接着处理。想叫停，@ 它说一声“暂停”。
- **想加机器也简单。** 每台电脑各跑一份，进同一个 Discord 服务器就是一支队伍，电脑之间不需要互相连通。
- **会自己判断该谁回。** 开启 `smart` 模式后，没点名的消息交给本机的小模型分流。Apple Silicon 用 MLX，其他机器用 Ollama，分流不花 API 费用。
- **12 个现成人设和头像。** 清单里填一个 ID 就上岗，也可以换成你自己写的人设和头像。
- **Codex 互不打扰。** 机器人用的 Codex 有独立的配置目录，和你桌面上自己在用的 Codex 会话分开。
- **自带预演、体检和回滚。** `apply --dry-run` 先验 Token 和权限，`doctor` 查代理、路由和模型端点，出了问题有现成的回滚步骤。
- **在 Windows 上天天实战。** 作者自己的队伍每天跑在 Windows 上，上面那些修复就是这么磨出来的。

## 它怎么运作

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/discord-ai-team/how-zh-dark.svg">
    <img src="docs/assets/discord-ai-team/how-zh-light.svg" width="100%" alt="discord-ai-team 怎么运作：四步：1 你在频道里 @ 一个 AI，交代一句话；2 消息到达你电脑上的 bothouse，不经过额外的中转服务器；3 对应的命令行工具（Claude Code、Codex、Gemini CLI）在本机查日志、改代码、跑测试；4 过程显示成进度卡，做完把结果贴回频道。干活途中再发消息不会丢。">
  </picture>
</p>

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

## 这个版本改了什么

在 bothouse v0.1.111 的基础上，只围绕「一台电脑上的 Discord 小队」这一种用法动手：

| 方面 | discord-ai-team |
| --- | --- |
| 定位 | 小而专：只做 Discord 单机小队 |
| 接入 Discord | 一份 `team.toml` 加三条命令，可预演、可体检 |
| 协作规矩 | 多一套[铁三角](#铁三角)协作规程：开工前两个 AI 先商量方案，六段派活单，验收分两级，打回 2 轮熔断 |
| 进度卡 | 命令还没跑完时，如实显示“命令还在跑” |
| Windows 钩子 | 子脚本统一以 UTF-8 启动 |
| Codex 子智能体 | 一轮结束时还在跑的子智能体进程保留，做完再叫醒会话收结果 |
| 安装包 | 没有。套件装的是 bothouse 的发布版，进度卡、Windows 钩子、Codex 子智能体这三处修复要[从源码编译](#从源码编译) |
| 更新 | 个人维护，按需跟进 |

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
- 内置角色的人设和头像来自上游，品牌徽标头像里的标志是各自所有者的商标。来源和处理方式见[角色库里的说明](https://github.com/wcy-wcy1/discord-ai-team/tree/v5-pure-discord-v0.1.111/deploy/personas)。 这一页和协作规程图片里的 Q 版头像同样来自上游的内置头像，上游注明的参考来源是 [hunmer/aboutme-pets](https://github.com/hunmer/aboutme-pets)。
- 本仓库与上游项目没有隶属关系，也不代表上游。程序本体的问题请到[官方仓库](https://github.com/zuiho-kai/bothouse/issues)反馈；套件或这里的改动有问题，在本仓库提 Issue。
