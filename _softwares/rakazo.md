---
layout: software
title: "Rakazo"
slug: rakazo
tagline: "Self-hosted AI agent platform with persistent memory and computer use"
type: open-source
license: Apache-2.0
website: https://rakazo.com
developer: "Inbox Zero Inc."
repository: https://github.com/elie222/rakazo
latest_version: "0.16.0"
version_checked_at: 2026-11-29
platforms: [Web, Windows, macOS, Linux, Android, iOS]
category: ai-agent
self_hostable: true
logo: /assets/images/software/rakazo.png
alternative_to: []
description: "Rakazo is an open source, self-hosted AI agent platform: bots with persistent memory, scheduled routines, and computer/browser access, usable with any model."
last_modified_at: 2026-11-29
---

## Overview

Rakazo is an open source platform for running AI agents ("bots") that persist over time rather than resetting after each conversation. Each bot keeps its own memory, can be given scheduled or webhook-triggered routines to run on its own, and gets access to a sandboxed computer — a browser, terminal, and files it can act on — rather than being limited to text replies. It's developed by Inbox Zero Inc. and released under the Apache-2.0 license, with the full source available on GitHub.

The project positions itself as an open, self-hostable alternative to proprietary AI "teammate" or agent products such as Grok Bot, Meta's Muse, OpenAI's Dots, and similar tools from Hermes Agent and Claude Duet. Unlike those closed, vendor-hosted services, Rakazo can run entirely on infrastructure you control, and it isn't tied to a single AI provider: it works with Claude, ChatGPT, OpenRouter, Grok, or locally run models through Ollama or LM Studio.

## Key Features

- **Persistent memory** — Bots retain context and information across sessions instead of starting fresh each time
- **Routines** — Scheduled or webhook-triggered tasks a bot runs without a human starting the conversation
- **Computer and browser use** — Each bot can get its own sandboxed computer (browser, terminal, files) to act on, run in Docker, the cloud, or on your own machine
- **Group chats and delegation** — Multiple bots can work together in a shared chat, @mention each other, and split up tasks via subagents
- **Model-agnostic** — Works with Claude, ChatGPT, OpenRouter, Grok, or self-hosted models via Ollama and LM Studio, using your own API keys
- **Integrations** — Connects to services like Gmail, Slack, GitHub, and Notion via MCP or OpenAPI
- **Cross-platform clients** — Web, desktop apps for Windows, macOS, and Linux, plus iOS and Android

## Use Cases

- **Self-hosted AI automation** — Running scheduled or triggered tasks (monitoring, reporting, routine chores) without a hosted bot service
- **Multi-agent workflows** — Coordinating several bots in a group chat to divide and check each other's work
- **Browser and computer automation** — Giving an agent its own sandboxed desktop to operate web apps or scripts on your behalf
- **Privacy-conscious AI assistants** — Running agents against local models or your own API keys instead of a vendor-hosted chat product

## Who It's For

Rakazo suits users and teams who want an AI "teammate" that can act on its own schedule and operate a real computer environment, but without depending on a closed, vendor-hosted platform like Grok Bot or Meta's Muse. Because it's self-hostable and works with any model provider, it's a fit for privacy-conscious users and organizations that want to keep agent memory, credentials, and integrations on infrastructure they control.
