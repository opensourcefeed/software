---
layout: software
title: "Stoat"
seo_title: "Stoat (formerly Revolt): Open Source Discord-Style Chat"
slug: stoat
tagline: "Open source community chat with servers, channels, and voice (formerly Revolt)"
type: open-source
license: AGPL-3.0
license_note: "The server, web, desktop, and mobile apps are AGPL-3.0; client SDKs and some supporting libraries use MIT or Apache-2.0."
website: https://stoat.chat
developer: "Stoat (formerly Revolt)"
repository: https://github.com/stoatchat/stoatchat
platforms: [Windows, macOS, Linux, Android, iOS, Web]
category: communication
self_hostable: true
logo: /assets/images/software/stoat.svg
alternative_to:
  - discord
description: "Stoat, formerly Revolt, is an open source chat platform with Discord-style servers, text and voice channels, roles, and bots, available hosted or self-hosted."
last_modified_at: 2026-12-14
faq:
  - question: "Is Stoat the same as Revolt?"
    answer: "Yes. Revolt was renamed Stoat in October 2025. Accounts, servers, and features carried over unchanged; the service moved to the stoat.chat domain."
  - question: "Can I self-host Stoat?"
    answer: "Yes. The project publishes a Docker Compose setup in its self-hosted repository. Voice and video run through a bundled LiveKit server, which needs its own TCP and UDP ports open to the internet."
  - question: "Is Stoat end-to-end encrypted?"
    answer: "No. Like Discord, Stoat stores messages on the server unencrypted end to end. If you need end-to-end encryption, Element on Matrix is the better fit."
---

## Overview

Stoat is an open source chat platform modeled on the community-server layout that Discord popularized: users join servers, each server is split into text and voice channels, and server owners manage members through roles and permissions. The project was originally called Revolt and was renamed Stoat in October 2025; existing accounts, servers, and invite links continued to work after the change.

The backend is written in Rust and released under the AGPL-3.0, as are the official web, desktop, Android, and iOS apps. Most people use the free hosted service at stoat.chat, but the same software can be run on your own server with Docker Compose. Voice and video use LiveKit, an open source WebRTC media server; video calls and screen sharing were added to the hosted service in mid-2026.

## Is Stoat Open Source?

Yes. The Stoat server (REST API, WebSocket events server, file server, and supporting daemons) is licensed under the AGPL-3.0-or-later, and the source is public on [GitHub](https://github.com/stoatchat). The web, desktop, Android, and iOS clients are also AGPL-3.0. Client SDKs for JavaScript and Python are MIT-licensed, so bots and integrations built on them can use permissive terms.

## Key Features

- **Servers and channels**: communities organized into text and voice channels, grouped into categories
- **Roles and permissions**: per-server roles with channel-level permission overrides for moderation
- **Voice and video**: voice channels, video calls, and screen sharing through LiveKit
- **Bots and API**: a public REST and WebSocket API with official JavaScript and Python SDKs for writing bots
- **Custom emoji and profiles**: per-server emoji, user profiles, and status messages
- **Group DMs**: direct and small-group conversations outside servers
- **Self-hosting**: an official Docker Compose deployment for running a private instance

## Use Cases

- **Gaming and hobby communities**: server-and-channel chat with drop-in voice, in the same layout members already know
- **Open source project communities**: a public community space that isn't tied to a proprietary platform
- **Private groups**: a self-hosted instance for a club, guild, or friend group that wants to keep its own data

## Who It's For

Stoat is for communities that want the server, channel, and voice-room experience of Discord without depending on a proprietary service. It is the closest open source match to Discord's interface. Communities that need end-to-end encryption or federation between servers should look at Element on Matrix instead, and Stoat's bot ecosystem is far smaller than Discord's.
