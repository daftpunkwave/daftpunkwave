<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-dark.svg" alt="Lucien · game × agent engineer" width="100%">
</picture>

<sub><a href="README.md">简体中文</a> &nbsp;·&nbsp; <b>English</b></sub>

<sub><a href="#player">Player</a> &nbsp;▸&nbsp; <a href="#main-quests">Main quests</a> &nbsp;▸&nbsp; <a href="#hidden-levels">Hidden levels</a> &nbsp;▸&nbsp; <a href="#loadout">Loadout</a> &nbsp;▸&nbsp; <a href="#side-b">Side B</a></sub>

</div>

## Player

What I build fits in one line: **NPCs that live in a game the way players do.** They see only what a player sees, keep their word, remember who helped them, sleep at night, and still wake up when their city is attacked at 3 a.m.

I was making my own games before agents took off, then found that building agents for games was even more fun, so the two tracks merged into one. Day to day I also help develop and maintain *Game of Thrones: Winter Is Coming* at Yoozoo Games in Shanghai.

```yaml
player:   Lucien
class:    game × agent engineer
fav_lang: C#                # though I write TypeScript and Python the most
rule:     an agent sees only what a player sees
bgm:      House / Trance — Daft Punk, Deadmau5, Eric Prydz, Kygo
paddock:  F1 · MotoGP · GT
```

## Main quests

Side A has two tracks, each answering half of one question: how an agent plugs into a real game, and once it is in, what kind of mind makes it feel alive.

### A1 · [game-agent](https://github.com/daftpunkwave/game-agent)

> **A game agent is a game client without a screen.**

An open runtime for language-model agents that play real games through the game's own interface: the same commands, the same rules, the same information a human player has. Hand it a local mod's MCP server or an online game's client protocol, and it connects, watches, decides and acts like a player without rendering a single frame.

- **Events are pushed, not requested.** Being scouted, attacked or called for help arrives as server events, into a cursor-addressed inbox per agent; request–response channels such as MCP only carry actions.
- **A reply is not a result.** `accepted` means queued; the battle may resolve forty minutes later. Commands enter an intent ledger and settle only when the game reports the outcome; a send that dies mid-flight is recorded as *in doubt* and reconciled by query, never resent blindly.
- **The model stays off the hot path.** Routines run as behavior-tree rules at zero token cost; the model is consulted only at explicit AI nodes, once per wake-up, with a narrowed tool set.

<sub>`TypeScript` `Node.js` `MCP` `Behavior Tree` &nbsp;·&nbsp; Early development · core, behavior trees, gateways, MCP transport and CLI are tested</sub>

### A2 · [world-prism](https://github.com/daftpunkwave/world-prism)

> **Earth, 2964. Greyport. Prologue: *Before the Floodgate*.**

A single-player, light-numbers strategy game that doubles as a long-horizon observatory for LLM agents. NPCs act on their own stance, perception and history: they accept, refuse and haggle. Memory, perception and decision-making are swappable modules, and every action traces back to the observations, memories, tool results and model calls behind it.

- **Prologue slice:** 7 in-game days, 6 locations, 3 resources and 15 agent identities on stage: 8 supporters, 4 AI faction leaders, 3 outsiders.
- **Research console:** module assembly, model mounting, world timeline, agent inspector, per-turn evidence, evaluation comparisons and traces, so memory strategies can be compared inside the same world.
- **Minimal host, all-function plugins:** every game, agent, platform and client function goes through versioned contracts; swap an implementation without touching its callers.

<sub>`TypeScript` `Fastify` `WebSocket` `Vite` `Godot C#` &nbsp;·&nbsp; The 2.5D web graybox prologue is playable; the native target is a 3D Godot C# client</sub>

## Hidden levels

Levels not unlocked yet, plus a tool built along the way.

| Level | What it is | Status |
| :-- | :-- | :-- |
| [memory-mcp](https://github.com/daftpunkwave/game-aegnt-memory-mcp) | Memory service for game agents, over MCP | `LOCKED` |
| [gotpc-ai-npc](https://github.com/daftpunkwave/gotpc-ai-npc) | AI NPC experiments | `LOCKED` |
| [dsh-github-pane](https://github.com/daftpunkwave/dsh-github-pane) | DeepSeek Harness plugin: review PRs, issues and discussions in the sidebar | `CLEARED` |

## Loadout

**Languages** &nbsp;
![TypeScript](https://img.shields.io/badge/TypeScript-1A1A22?style=flat-square&logo=typescript&logoColor=F4C25B)
![C#](https://img.shields.io/badge/C%23-1A1A22?style=flat-square&logo=dotnet&logoColor=F4C25B)
![Python](https://img.shields.io/badge/Python-1A1A22?style=flat-square&logo=python&logoColor=F4C25B)
![Rust](https://img.shields.io/badge/Rust-1A1A22?style=flat-square&logo=rust&logoColor=F4C25B)
![Go](https://img.shields.io/badge/Go-1A1A22?style=flat-square&logo=go&logoColor=F4C25B)

**Game** &nbsp;
![Godot](https://img.shields.io/badge/Godot-1A1A22?style=flat-square&logo=godotengine&logoColor=F4C25B)
![.NET](https://img.shields.io/badge/.NET-1A1A22?style=flat-square&logo=dotnet&logoColor=F4C25B)
![Behavior Tree](https://img.shields.io/badge/Behavior_Tree-1A1A22?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjRjRDMjVCIiBzdHJva2Utd2lkdGg9IjIiPjxwYXRoIGQ9Ik0xMiA3djRNMTIgMTFINnY2TTEyIDExaDZ2NiIvPjxyZWN0IHg9IjkiIHk9IjIiIHdpZHRoPSI2IiBoZWlnaHQ9IjUiIHJ4PSIxIiBmaWxsPSIjRjRDMjVCIi8%2BPHJlY3QgeD0iMyIgeT0iMTciIHdpZHRoPSI2IiBoZWlnaHQ9IjUiIHJ4PSIxIiBmaWxsPSIjRjRDMjVCIi8%2BPHJlY3QgeD0iMTUiIHk9IjE3IiB3aWR0aD0iNiIgaGVpZ2h0PSI1IiByeD0iMSIgZmlsbD0iI0Y0QzI1QiIvPjwvc3ZnPg%3D%3D)
![Three.js](https://img.shields.io/badge/Three.js-1A1A22?style=flat-square&logo=threedotjs&logoColor=F4C25B)

**Agents** &nbsp;
![MCP](https://img.shields.io/badge/MCP-1A1A22?style=flat-square&logo=modelcontextprotocol&logoColor=F4C25B)
![Claude Agent SDK](https://img.shields.io/badge/Claude_Agent_SDK-1A1A22?style=flat-square&logo=claude&logoColor=F4C25B)
![OpenAI SDK](https://img.shields.io/badge/OpenAI_SDK-1A1A22?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjRjRDMjVCIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTggM0g3YTIgMiAwIDAgMC0yIDJ2NGEyIDIgMCAwIDEtMiAyIDIgMiAwIDAgMSAyIDJ2NGEyIDIgMCAwIDAgMiAyaDFNMTYgM2gxYTIgMiAwIDAgMSAyIDJ2NGEyIDIgMCAwIDAgMiAyIDIgMiAwIDAgMC0yIDJ2NGEyIDIgMCAwIDEtMiAyaC0xIi8%2BPC9zdmc%2B)
![LangGraph](https://img.shields.io/badge/LangGraph-1A1A22?style=flat-square&logo=langgraph&logoColor=F4C25B)

**Engineering** &nbsp;
![Node.js](https://img.shields.io/badge/Node.js-1A1A22?style=flat-square&logo=nodedotjs&logoColor=F4C25B)
![Fastify](https://img.shields.io/badge/Fastify-1A1A22?style=flat-square&logo=fastify&logoColor=F4C25B)
![Vite](https://img.shields.io/badge/Vite-1A1A22?style=flat-square&logo=vite&logoColor=F4C25B)
![React](https://img.shields.io/badge/React-1A1A22?style=flat-square&logo=react&logoColor=F4C25B)
![pnpm](https://img.shields.io/badge/pnpm-1A1A22?style=flat-square&logo=pnpm&logoColor=F4C25B)
![Vitest](https://img.shields.io/badge/Vitest-1A1A22?style=flat-square&logo=vitest&logoColor=F4C25B)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1A1A22?style=flat-square&logo=githubactions&logoColor=F4C25B)

## Side B

The agent-infrastructure line lives on my other account, [@daftpunkwav](https://github.com/daftpunkwav); each track's liner notes (the mechanism details) are over there.

| # | Track | In one line | |
| :-: | :-- | :-- | :-- |
| B1 | [real-mock](https://github.com/daftpunkwav/real-mock) | Resume review and multi-round live-voice mock interviews | Python |
| B2 | [agent-prism](https://github.com/daftpunkwav/agent-prism) | One prompt, many frameworks and models, run side by side | TypeScript |
| B3 | [wave-code](https://github.com/daftpunkwav/wave-code) | Rust coding agent; a journal means a crash loses at most one step | Rust |
| B4 | [breakwater](https://github.com/daftpunkwav/breakwater) | Multi-protocol LLM gateway with hand-built reliability | Go |
| B5 | [rutter](https://github.com/daftpunkwav/rutter) | A real browser for agents; risky actions need human approval | Rust |
| B6 | [voyager](https://github.com/daftpunkwav/voyager) | Local-first workbench; humans and agents share one capability layer | Python |
| B7 | [cn-websearch-mcp](https://github.com/daftpunkwav/cn-websearch-mcp) | Four search providers, one MCP tool; fallback or parallel de-dup | TypeScript |
| B8 | [re-resume](https://github.com/daftpunkwav/re-resume) | Local-first resume workbench; agent writes capped at the type level | TypeScript |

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

<sub>Thanks for playing.</sub>

</div>
