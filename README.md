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
  <img src="https://img.shields.io/badge/%E5%9F%BA%E4%BA%8E-bothouse%20v0.1.89-6d5cf0?style=flat-square" alt="基于 bothouse v0.1.89">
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
  <a href="#公开版有哪些内容">公开版内容</a> ·
  <a href="#从源码编译">从源码编译</a>
</p>

<p align="center">
  <b>三个 AI，一个铁三角：在频道里 @ 一下，它们就在你的电脑上开工。</b>
</p>

把 Claude Code、Codex、Gemini CLI 变成住在同一个 Discord 服务器里的三个队友。你交代一句话，它们就在你自己的电脑上查日志、改代码、跑测试，做完把结果贴回频道。招牌是[铁三角](#铁三角)：主脑、执行、参谋三个角色先商量方案，再动手，换人验收。不用网页大厅，不用内网穿透，不用第二台机器：一个人，也能带一支 AI 研发小队。

> 这是 [wcy-wcy1](https://github.com/wcy-wcy1) 个人维护的非官方版本，在开源项目 [bothouse](https://github.com/zuiho-kai/bothouse) 的基础上打磨而来。官方版本请到 [zuiho-kai/bothouse](https://github.com/zuiho-kai/bothouse)。
>
> **公开存档** · 本仓库只公开 `main`，包含基于 bothouse v0.1.89 的源码、铁三角协作规程和 Windows 部署说明。想组队可以从[三步上手](#三步上手)开始，想运行这个存档版本请看[从源码编译](#从源码编译)。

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

- **先从一个角色试起。** 有一台电脑、一个能管理的 Discord 服务器和一个已登录的命令行工具，就能先跑通一条消息。
- **一套工具也能组队。** 三个角色可以[共用同一套 CLI](docs/single-cli-team.md)，各自保留会话和人设。每个角色需要自己的 Discord 机器人。
- **分工写得清楚。** [协作规程](docs/discord-ai-team/team-protocol.md#可以直接粘贴的规则)里有现成的规则，改掉角色名就能用。执行负责交付，参谋独立验收。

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

**1. 安装并打开 bothouse**

先在本机登录一个 CLI，例如 Claude Code、Codex 或 Gemini CLI。想直接体验，可以从 [bothouse 官方发布页](https://github.com/zuiho-kai/bothouse/releases) 下载适合自己系统的版本，按[安装指南](docs/GETTING_STARTED.md)启动。上游发布版的界面可能与本存档不同。要运行公开 `main` 的代码，请先[从源码编译](#从源码编译)。

**2. 接入 Discord**

在 [Discord 开发者后台](https://discord.com/developers/applications) 为每个角色创建一个机器人，打开 **Message Content Intent**。首次启动时，在本机向导中选择 Discord，填入各自的 Token，选好服务器、频道和对应的 CLI。已有配置时，可在管理面板的「项目」页选择「添加项目」。

机器人可以在本机执行命令。个人使用时，请在「谁能指挥这些机器人」里填自己的 Discord 用户 ID。Token 只填在本机向导里，请勿发到频道或提交到仓库。

**3. 邀请机器人并验证**

保存配置，按向导提示逐个邀请机器人加入服务器，选择「重启生效」。在频道里 @ 一个机器人，问它「你现在负责什么？」。收到回复后，再按[协作规程](docs/discord-ai-team/team-protocol.md)分配三个角色。

没有收到回复时，请按 [Discord 接入指南](docs/platforms/discord.md)检查权限、所有者和邀请状态。多个角色的分流设置见[向导详解](docs/connect-discord-feishu.md)。

## 公开版有哪些内容

| 想做什么 | 从这里开始 |
| --- | --- |
| 配置单机 Discord 小队 | [Discord 接入指南](docs/platforms/discord.md) |
| 让三个角色共同规划、分工、验收 | [铁三角协作规程](docs/discord-ai-team/team-protocol.md) |
| 查看早期的 Windows 双机大厅方案 | [双机部署说明](deploy/windows-team/README.md) |
| 阅读或编译公开源码 | [桥接程序](bridge/) · [面板构建说明](docs/dashboard-source-build.md) |

## 从源码编译

以下命令适用于有 Git、Go 1.25 或更高版本、Node.js、pnpm 10 和 Make 的类 Unix 环境。Windows 用户可以在 WSL 中构建 Linux 版本。需要原生 Windows 安装包时，请参阅[安装指南](docs/GETTING_STARTED.md)。

```sh
git clone --depth 1 --branch main https://github.com/wcy-wcy1/discord-ai-team.git
cd discord-ai-team/bridge
make build
./bothouse web --check
./bothouse
```

`make build` 会先构建管理面板和随附组件。`web --check` 用于确认面板已嵌入。这个存档没有发布标签，默认构建的版本号显示为 `dev`。首次运行后，继续[接入 Discord](docs/platforms/discord.md)。

## 来源与许可

- 本仓库基于 [zuiho-kai/bothouse](https://github.com/zuiho-kai/bothouse) 修改，上游版权归 zuiho-kai 和 bothouse 贡献者所有。`bridge/` 里还包含来自 [chenhg5/cc-connect](https://github.com/chenhg5/cc-connect) 的代码（MIT）。没有他们的工作就没有这个仓库。
- 本仓库沿用上游的许可：[Apache-2.0](LICENSE)。各部分的来源和许可边界见 [NOTICE](NOTICE)、[LICENSING.md](LICENSING.md)、[SOURCE_ORIGINS.md](SOURCE_ORIGINS.md) 和 [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md)，这些文件原样保留。
- 内置角色的人设和头像来自上游，品牌徽标头像里的标志是各自所有者的商标。这一页和协作规程图片里的 Q 版头像同样来自上游的内置头像，上游注明的参考来源是 [hunmer/aboutme-pets](https://github.com/hunmer/aboutme-pets)。
- 本仓库与上游项目没有隶属关系，也不代表上游。程序本体的问题请到[官方仓库](https://github.com/zuiho-kai/bothouse/issues)反馈；本仓库的文档或改动有问题，请在这里提 Issue。
