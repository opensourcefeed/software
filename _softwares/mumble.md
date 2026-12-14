---
layout: software
title: "Mumble"
slug: mumble
tagline: "Low-latency open source voice chat for gaming and groups"
type: open-source
license: BSD-3-Clause
license_note: "Mumble uses a BSD-style license (a minor variant of BSD-3-Clause). Some bundled third-party components carry their own licenses."
website: https://www.mumble.info
developer: "The Mumble Developers"
repository: https://github.com/mumble-voip/mumble
platforms: [Windows, macOS, Linux]
category: communication
self_hostable: true
logo: /assets/images/software/mumble.svg
alternative_to:
  - discord
description: "Mumble is a free, open source, low-latency voice chat app with a self-hosted server, positional audio for games, and encrypted voice and control traffic."
last_modified_at: 2026-12-14
faq:
  - question: "Is Mumble still maintained?"
    answer: "Yes. The 1.5 series receives regular stable releases, and the 1.6 series, which adds a new database backend, was in release-candidate testing during 2026."
  - question: "Does Mumble work on phones?"
    answer: "The official project ships desktop clients for Windows, macOS, and Linux. On Android, the third-party Mumla app connects to Mumble servers."
  - question: "What is the Mumble server called?"
    answer: "The server was historically called Murmur and is now distributed as mumble-server. It runs on Linux, Windows, and macOS, and many hosting providers offer it preinstalled."
---

## Overview

Mumble is an open source voice chat application first released in 2005, built for low latency and clear audio during online games. It uses a client-server model: you run (or rent) a Mumble server, and users connect to it with the Mumble desktop client. The server is organized as a tree of channels, and access to each channel is controlled with groups and access control lists (ACLs).

Mumble is voice-first. Text chat exists but is basic and has no persistent message history, so it is commonly used alongside a separate text platform. Its strengths are audio quality, very low delay, and the fact that a small server can host many simultaneous speakers on modest hardware.

## Is Mumble Open Source?

Yes. Mumble's client and server are released under a BSD-style license that is a minor variant of the BSD-3-Clause license, and the source is on [GitHub](https://github.com/mumble-voip/mumble). There is no paid edition; the official project does not run a hosted service, so every Mumble server is operated by a community, company, or hosting provider.

## Key Features

- **Low-latency voice**: Opus codec with tuning for minimal delay
- **Positional audio**: in supported games, voices are placed in 3D space based on each player's in-game position
- **Channel tree with ACLs**: nested channels, groups, and fine-grained permissions
- **Encryption**: TLS for the control channel and OCB-AES128 for voice packets
- **Certificate-based identity**: users can authenticate with client certificates instead of passwords
- **In-game overlay**: shows who is speaking while a game is running
- **Push-to-talk and voice activation**: per-user input modes with noise suppression

## Use Cases

- **Gaming groups and clans**: voice during play, especially where positional audio is supported
- **Self-hosted voice for communities**: an always-on voice server alongside a text chat platform
- **Low-bandwidth or older hardware**: voice that runs well on modest servers and connections
- **Events and radio-style setups**: large channels with talk permissions limited to certain users

## Who It's For

Mumble is for groups that care most about voice quality and latency and want to run their own server. It replaces Discord's voice channels well but not its text chat, roles-and-bots ecosystem, or video. Pair it with a text platform such as Stoat, Element, or Zulip if your community needs both.
