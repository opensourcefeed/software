---
layout: software
title: "OpenClaw"
slug: openclaw
tagline: "Self-hosted AI assistant that runs on your own devices and chats"
type: open-source
license: MIT
website: https://openclaw.ai
developer: "OpenClaw Foundation"
repository: https://github.com/openclaw/openclaw
latest_version: "2026.11.12"
version_checked_at: 2026-11-29
platforms: [macOS, Windows, Linux, Android, iOS]
category: ai-agent
self_hostable: true
logo: /assets/images/software/openclaw.svg
alternative_to: []
description: "OpenClaw is an open source AI assistant that runs on your own hardware and connects to chat platforms like Discord, Slack, Telegram, and WhatsApp."
last_modified_at: 2026-11-29
---

## Overview

OpenClaw is an open source AI assistant designed to run entirely on hardware you control, rather than as a hosted, vendor-operated service. A local "Gateway" acts as the control plane for sessions, tools, and connections, and it meets users in the messaging platforms they already use — Discord, Slack, Microsoft Teams, Telegram, WhatsApp, iMessage, and over 20 others — alongside native apps for macOS, iOS, Android, Windows, and Linux. The project is released under the MIT license and stewarded by the OpenClaw Foundation, an independent 501(c)(3) nonprofit, with no paid tier or hosted product.

State, memory, and credentials are kept on the user's own hardware rather than a vendor's servers. The underlying model and agent harness — Claude, Codex, or a locally run model — are swappable plugins, so OpenClaw isn't tied to a single AI provider. The same Gateway setup can run as a personal assistant on one person's laptop or, with different configuration, as a shared "multiplayer" assistant for a group.

## Key Features

- **Local Gateway** — A self-hosted control plane that manages sessions, tools, events, and channel connections on your own hardware
- **Messaging platform integration** — Connects to Discord, Slack, Microsoft Teams, Telegram, WhatsApp, iMessage, Google Chat, Signal, and other channels
- **Native cross-platform apps** — Control UI, CLI, and TUI, plus companion apps for macOS, iOS, Android, Windows, and Linux
- **Model-agnostic** — Claude, Codex, and local models are swappable plugins rather than a fixed dependency
- **Tools, skills, and plugins** — An extensible system for adding capabilities, including device-local actions like voice, camera, and screen access on supported platforms
- **Multiplayer mode** — The same Gateway can be configured as a shared assistant for a group rather than a single user

## Use Cases

- **Personal AI assistant** — Running a private assistant on your own laptop or server with no hosted subscription
- **Team or shared assistants** — Configuring a shared Gateway so a group can interact with the same assistant across chat platforms
- **Cross-platform messaging automation** — Reaching the same assistant from Discord, Slack, Telegram, WhatsApp, and other channels without separate bots for each
- **Privacy-conscious AI use** — Keeping memory, credentials, and conversation state on infrastructure you control instead of a vendor's cloud

## Who It's For

OpenClaw is aimed at individuals and teams who want an AI assistant that lives in the messaging platforms they already use, without handing memory, credentials, or conversation data to a hosted vendor. Its nonprofit stewardship and MIT license make it a fit for users who want long-term assurance against a vendor shutting down or monetizing a hosted product, and its plugin-based model support suits anyone who wants to choose or switch AI providers freely.
