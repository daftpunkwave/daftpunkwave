<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-dark.svg" alt="Lucien · game × agent engineer" width="100%">
</picture>

<sub><b>简体中文</b> &nbsp;·&nbsp; <a href="README.en.md">English</a></sub>

<sub><a href="#玩家档案">玩家档案</a> &nbsp;▸&nbsp; <a href="#主线任务">主线任务</a> &nbsp;▸&nbsp; <a href="#隐藏关">隐藏关</a> &nbsp;▸&nbsp; <a href="#装备栏">装备栏</a> &nbsp;▸&nbsp; <a href="#b-面">B 面</a></sub>

</div>

## 玩家档案

我在做的事可以压成一句话：**让 NPC 像玩家一样活在游戏里。** 它只看得到玩家看得到的东西，答应过的事会兑现，记得谁帮过它，夜里会睡觉，凌晨三点城被打了也会醒过来应对。

Agent 火起来之前我在自己做游戏，后来发现给游戏做 Agent 更有意思，两条线就并成了一条。平时在上海游族参与《权力的游戏：凛冬将至》的开发和维护。

```yaml
player:   Lucien
class:    game × agent engineer
fav_lang: C#                # 写得最多的其实是 TypeScript 和 Python
rule:     an agent sees only what a player sees
bgm:      House / Trance — Daft Punk, Deadmau5, Eric Prydz, Kygo
paddock:  F1 · MotoGP · GT
```

## 主线任务

A 面两首，回答的是同一个问题的两半：Agent 怎么接进一个真实的游戏；接进去之后，什么样的「脑子」让它更像一个活人。

### A1 · [game-agent](https://github.com/daftpunkwave/game-agent)

> **A game agent is a game client without a screen.**

一个让语言模型通过游戏自身接口去玩真实游戏的运行时：同样的指令、同样的规则、同样的信息。接上本地 mod 暴露的 MCP 服务，或者在线游戏的客户端协议，它就像玩家一样连上、观察、决策、行动，不渲染一帧画面。

- **事件是推来的**：被侦察、被攻击、被求援都由服务端主动推送，进每个 Agent 按游标读取的收件箱；MCP 这类请求-响应通道只负责下指令。
- **回执不等于结果**：`accepted` 只说明进了队列，战斗可能四十分钟后才结算。指令先记进意图账本，等游戏报告结果再销账；发到一半断掉的记为「存疑」，靠查询对账，不盲目重发。
- **模型不在热路径上**：例行操作交给行为树按规则跑，不花 token；只在显式的 AI 节点才问模型，每次唤醒问一次，工具集也收窄。

<sub>`TypeScript` `Node.js` `MCP` `Behavior Tree` &nbsp;·&nbsp; 早期开发 · 内核、行为树、网关、MCP 传输和 CLI 已有测试</sub>

### A2 · [world-prism](https://github.com/daftpunkwave/world-prism)

> **2964 年的地球，灰港。序章「水闸之前」。**

一款单人轻数值 SLG，也是一个 LLM Agent 的长时程观测台。NPC 按自己的立场、感知和经历行动，会接受、拒绝、讨价还价；记忆、感知、决策都是可替换的模块，每一个行为都能追溯到它依据的观察、记忆、工具结果和模型调用。

- **序章切片**：7 个游戏日、6 个地点、3 种资源，15 个 Agent 身份同场：8 名支持者、4 名 AI 党魁、3 名外域角色。
- **研究控制台**：模块装配、模型挂载、世界时间线、Agent 检查器、turn 证据、评估对比和 trace，在同一个世界里比较不同的记忆策略。
- **最小宿主 + 全职能插件**：游戏、Agent、平台、客户端的每项职能都走版本化契约，换掉实现不用改调用方。

<sub>`TypeScript` `Fastify` `WebSocket` `Vite` `Godot C#` &nbsp;·&nbsp; 网页 2.5D 灰盒序章可玩，原生目标是 Godot C# 的 3D 客户端</sub>

## 隐藏关

还没解锁的关卡，和顺手做的小工具。

| 关卡 | 说明 | 状态 |
| :-- | :-- | :-- |
| [memory-mcp](https://github.com/daftpunkwave/game-aegnt-memory-mcp) | 游戏 Agent 的记忆服务，走 MCP | `LOCKED` |
| [gotpc-ai-npc](https://github.com/daftpunkwave/gotpc-ai-npc) | AI NPC 实验 | `LOCKED` |
| [dsh-github-pane](https://github.com/daftpunkwave/dsh-github-pane) | DeepSeek Harness 插件：在侧栏里审 PR、issue 和 discussion | `CLEARED` |

## 装备栏

**语言** &nbsp;
![TypeScript](https://img.shields.io/badge/TypeScript-1A1A22?style=flat-square&logo=typescript&logoColor=F4C25B)
![C#](https://img.shields.io/badge/C%23-1A1A22?style=flat-square&logo=dotnet&logoColor=F4C25B)
![Python](https://img.shields.io/badge/Python-1A1A22?style=flat-square&logo=python&logoColor=F4C25B)
![Rust](https://img.shields.io/badge/Rust-1A1A22?style=flat-square&logo=rust&logoColor=F4C25B)
![Go](https://img.shields.io/badge/Go-1A1A22?style=flat-square&logo=go&logoColor=F4C25B)

**游戏** &nbsp;
![Godot](https://img.shields.io/badge/Godot-1A1A22?style=flat-square&logo=godotengine&logoColor=F4C25B)
![.NET](https://img.shields.io/badge/.NET-1A1A22?style=flat-square&logo=dotnet&logoColor=F4C25B)
![Behavior Tree](https://img.shields.io/badge/Behavior_Tree-1A1A22?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjRjRDMjVCIiBzdHJva2Utd2lkdGg9IjIiPjxwYXRoIGQ9Ik0xMiA3djRNMTIgMTFINnY2TTEyIDExaDZ2NiIvPjxyZWN0IHg9IjkiIHk9IjIiIHdpZHRoPSI2IiBoZWlnaHQ9IjUiIHJ4PSIxIiBmaWxsPSIjRjRDMjVCIi8%2BPHJlY3QgeD0iMyIgeT0iMTciIHdpZHRoPSI2IiBoZWlnaHQ9IjUiIHJ4PSIxIiBmaWxsPSIjRjRDMjVCIi8%2BPHJlY3QgeD0iMTUiIHk9IjE3IiB3aWR0aD0iNiIgaGVpZ2h0PSI1IiByeD0iMSIgZmlsbD0iI0Y0QzI1QiIvPjwvc3ZnPg%3D%3D)
![Three.js](https://img.shields.io/badge/Three.js-1A1A22?style=flat-square&logo=threedotjs&logoColor=F4C25B)

**Agent** &nbsp;
![MCP](https://img.shields.io/badge/MCP-1A1A22?style=flat-square&logo=modelcontextprotocol&logoColor=F4C25B)
![Claude Agent SDK](https://img.shields.io/badge/Claude_Agent_SDK-1A1A22?style=flat-square&logo=claude&logoColor=F4C25B)
![OpenAI SDK](https://img.shields.io/badge/OpenAI_SDK-1A1A22?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjRjRDMjVCIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTggM0g3YTIgMiAwIDAgMC0yIDJ2NGEyIDIgMCAwIDEtMiAyIDIgMiAwIDAgMSAyIDJ2NGEyIDIgMCAwIDAgMiAyaDFNMTYgM2gxYTIgMiAwIDAgMSAyIDJ2NGEyIDIgMCAwIDAgMiAyIDIgMiAwIDAgMC0yIDJ2NGEyIDIgMCAwIDEtMiAyaC0xIi8%2BPC9zdmc%2B)
![LangGraph](https://img.shields.io/badge/LangGraph-1A1A22?style=flat-square&logo=langgraph&logoColor=F4C25B)

**工程** &nbsp;
![Node.js](https://img.shields.io/badge/Node.js-1A1A22?style=flat-square&logo=nodedotjs&logoColor=F4C25B)
![Fastify](https://img.shields.io/badge/Fastify-1A1A22?style=flat-square&logo=fastify&logoColor=F4C25B)
![Vite](https://img.shields.io/badge/Vite-1A1A22?style=flat-square&logo=vite&logoColor=F4C25B)
![React](https://img.shields.io/badge/React-1A1A22?style=flat-square&logo=react&logoColor=F4C25B)
![pnpm](https://img.shields.io/badge/pnpm-1A1A22?style=flat-square&logo=pnpm&logoColor=F4C25B)
![Vitest](https://img.shields.io/badge/Vitest-1A1A22?style=flat-square&logo=vitest&logoColor=F4C25B)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1A1A22?style=flat-square&logo=githubactions&logoColor=F4C25B)

## B 面

Agent 基础设施这条线在另一个号 [@daftpunkwav](https://github.com/daftpunkwav) 上，每首的内页注释（机制细节）都写在那边。

| # | 曲目 | 一句话 | |
| :-: | :-- | :-- | :-- |
| B1 | [real-mock](https://github.com/daftpunkwav/real-mock) | 简历诊断和多轮实时语音模拟面试 | Python |
| B2 | [agent-prism](https://github.com/daftpunkwav/agent-prism) | 同一个 prompt 跨框架、模型、推理模式并排跑，trace 流式对比 | TypeScript |
| B3 | [wave-code](https://github.com/daftpunkwav/wave-code) | Rust 写的命令行编码代理，变更写进 journal，崩溃最多丢一步 | Rust |
| B4 | [breakwater](https://github.com/daftpunkwav/breakwater) | 多协议 LLM 网关，限流、熔断、有界重试和 lease 额度都是自己写的 | Go |
| B5 | [rutter](https://github.com/daftpunkwav/rutter) | 给 Agent 用的真实浏览器，写 cookie、传文件默认要人工批准 | Rust |
| B6 | [voyager](https://github.com/daftpunkwav/voyager) | 本地优先的工作台，人和 AI 走同一层能力、鉴权和审计 | Python |
| B7 | [cn-websearch-mcp](https://github.com/daftpunkwav/cn-websearch-mcp) | 四个搜索通道归一成一个 MCP 工具，逐个降级或并发去重 | TypeScript |
| B8 | [re-resume](https://github.com/daftpunkwav/re-resume) | 本地优先的桌面简历工作台，AI 的写权限在类型层封顶 | TypeScript |

<br>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/footer-light.svg">
  <img src="assets/footer-dark.svg" alt="Now playing: Harder, Better, Faster, Stronger — Daft Punk" width="100%">
</picture>

<a href="mailto:daftpunk.wav@outlook.com"><img alt="Outlook" src="https://img.shields.io/badge/daftpunk.wav%40outlook.com-1A1A22?style=flat-square&logo=minutemailer&logoColor=F4C25B"></a>
<a href="mailto:daftpunkwav@gmail.com"><img alt="Gmail" src="https://img.shields.io/badge/daftpunkwav%40gmail.com-1A1A22?style=flat-square&logo=gmail&logoColor=F4C25B"></a>
<a href="https://x.com/daftpunkwave"><img alt="X" src="https://img.shields.io/badge/%40daftpunkwave-1A1A22?style=flat-square&logo=x&logoColor=F4C25B"></a>
<a href="https://discord.com/users/daftpunkwav"><img alt="Discord" src="https://img.shields.io/badge/daftpunkwav-1A1A22?style=flat-square&logo=discord&logoColor=F4C25B"></a>

<sub>感谢游玩。</sub>

</div>
