---
title: 'Introducing RAVU, a self-hosted AI companion agent with an inner life'
date: 2026-12-25
author: 藍+85CD
tags:
  - Announcements
metas:
  description: Stays with you. Reaches out. Gets it done.
  image: /images/ravu-light.png
---

<picture>
  <source srcset="/images/ravu-dark.png" media="(prefers-color-scheme: dark)">
  <img src="/images/ravu-light.png" alt="RAVU">
</picture>

> RAVU is in early preview (`0.0.x`) with no compatibility guarantees. Configuration, data and journal formats, CLI flags, and plugin interfaces may change between versions without a migration.

## What is RAVU?

**[RAVU](https://github.com/moeru-ai/ravu)** is a self-hosted, persistent AI companion agent that runs on your own machine. It talks with you in the chat apps you already keep open (Telegram, Discord, Slack, and Matrix), keeps a local memory of what you shared, runs a small simulation of its own inner life, and helps with real tasks through a shell, MCP servers, and Skills.

## Getting started

Install the single binary on Linux (x64 / arm64) or Windows via WSL2 with systemd enabled:

```bash
curl -fsSL https://github.com/moeru-ai/ravu/releases/latest/download/install.sh | sh
```

On a fresh interactive terminal, the installer launches `ravu setup` right away. It walks you through picking a model provider (OpenAI, Anthropic, DeepSeek, OpenRouter, a ChatGPT Codex sign-in, or a custom endpoint), naming your character, setting your time zone, and connecting your chat app. Then it checks your environment with `ravu doctor` and installs a systemd user service.

> Want to skip automatic setup or update an existing binary? Run the same command again, or set `RAVU_NO_SETUP=1`.

## What makes RAVU different?

### An inner life, not just a system prompt

**The model decides what to say. The simulation decides how it feels.**

A small simulation runs alongside the language model, split into plugins you can tune or turn off:

- **Mood, Feelings, and Opinion**: shift with how people treat the agent. Live feelings fade over hours, while a share lingers as long-standing regard with a 30-day half-life.
- **Needs**: Connection and Autonomy rise over time. When a need builds up, the agent may wake up on its own to message you or do something in its workspace.
- **Sleep**: after roughly sixteen hours awake, the agent gets tired and chooses when to sleep for about eight hours. Incoming messages wait in the Journal until it wakes, though a direct message from you wakes it right away.
- **Bond**: the agent can choose to form or end a personal bond with someone its Opinion has warmed to (locked to you by default).
- **Silence**: a wake, reminder, or glance at a quiet group chat is never a forced duty to reply. Staying quiet is a valid choice.

Every piece is configurable in `config.toml`, or toggleable on the fly:

```toml
[plugins.needs.limits]
minGapMs = 1800000
quietHours = { from = 23, to = 7 }
```

```bash
# Use a smaller, cheaper model for quick background checks
ravu model --decision

# Or turn any part off
ravu plugin disable bond
```

### Local memory, no cloud required

There is no RAVU server, no account, and no telemetry. Only the model provider and chat platforms you configure see your traffic.

Everything the agent sees, says, and does stays on your machine in a local SQLite Journal (`ravu.db`) alongside plain Markdown notes (`MEMORY.md`) that you can open in any editor and back up daily.

### Real tools, with a guard

RAVU ships with a shell that runs on your machine, inside a Docker container, or over SSH. Every non-trivial command passes through a guard that checks it against your recent messages before it runs.

It also handles voice messages, images, web search, and MCP servers:

```bash
ravu mcp add my-server -- bun run server.ts
```

When you repeat a workflow, the agent can turn it into a reusable [Agent Skill](https://agentskills.io) and keep it in its workspace.

### Bring your own character

A character in RAVU is a folder following the Agent Skills layout, plus optional plugin settings in `agents/ravu.yaml`.

RAVU ships with one built-in preset, **Koi**, which you can install under any name. Want to make your own character with a coding agent? Use the `ravu-card-creator` skill:

```bash
npx skills add moeru-ai/ravu --skill ravu-card-creator
```

## Documentation

This post only scratches the surface. If you want to try RAVU, check out the docs at <https://ravu.moeru.ai> and the source code at [`moeru-ai/ravu`](https://github.com/moeru-ai/ravu) (AGPL-3.0).

Besides RAVU, we build plenty of other open-source AI projects too. Take a look at our [`moeru-ai` GitHub organization](https://github.com/moeru-ai)!
