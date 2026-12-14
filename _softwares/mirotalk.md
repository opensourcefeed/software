---
layout: software
title: "MiroTalk"
slug: mirotalk
tagline: "Self-hosted WebRTC video conferencing in the browser"
type: open-source
license: AGPL-3.0
license_note: "AGPL-3.0; one-time commercial licenses are sold separately for closed-source or rebranded use."
website: https://mirotalk.com
developer: "Miroslav Pejic"
repository: https://github.com/miroslavpejic85/mirotalksfu
platforms: [Web, Docker]
category: video-conferencing
self_hostable: true
logo: /assets/images/software/mirotalk.svg
alternative_to:
  - google-meet
  - zoom
description: "MiroTalk is a free, AGPL-3.0 video conferencing app you self-host, with browser meetings, screen sharing, recording, chat, and a whiteboard."
last_modified_at: 2026-12-14
faq:
  - question: "What is the difference between MiroTalk SFU and MiroTalk P2P?"
    answer: "MiroTalk P2P connects participants directly to each other, which suits small calls. MiroTalk SFU routes video through a mediasoup server, which scales to larger meetings. Both are open source under the AGPL-3.0."
  - question: "Do participants need an account to join MiroTalk?"
    answer: "No. Participants join a room from a link in the browser. Hosts can add room passwords or host protection on their own server."
  - question: "How do I self-host MiroTalk?"
    answer: "The project publishes Docker images and a Docker Compose template, and it can also run directly with Node.js."
---

## Overview

MiroTalk is an open source, browser-based video conferencing project created by Miroslav Pejic. It comes in two main editions: MiroTalk P2P, where participants connect directly to one another for small calls, and MiroTalk SFU, which uses the mediasoup selective forwarding unit to relay video through a server so larger meetings stay manageable.

Participants join from a link in a modern browser with no app or account. The project is developed actively, with frequent releases, and is designed to be self-hosted with Docker or Node.js. Public demo instances are available for trying it out before deploying your own server.

## Is MiroTalk Open Source?

Yes. MiroTalk SFU and MiroTalk P2P are released under the AGPL-3.0, with source on [GitHub](https://github.com/miroslavpejic85/mirotalksfu). The author also sells one-time commercial licenses for organizations that want to ship a closed-source or rebranded product based on it; self-hosting the open source version does not require one.

## Key Features

- **Browser meetings from a link**: no app or account needed for participants
- **Screen sharing**: share a screen, window, or tab
- **Recording**: in the browser, or server-side with per-participant audio
- **Chat and file sharing**: Markdown chat, emoji, and file transfer during meetings
- **Collaborative whiteboard**: shared drawing and a rich-text editor
- **Room protection**: passwords and host controls for private meetings
- **Self-hosting**: Docker images, a Docker Compose template, and Node.js install

## Use Cases

- **Team meetings on your own server**: video calls without a Google or Zoom account
- **Embedding video in another product**: rooms that can be linked or embedded in a web app
- **Small private calls**: the P2P edition for quick calls with minimal server load

## Who It's For

MiroTalk is for teams and developers who want a modern, self-hosted video meeting app that is quick to deploy with Docker. It is maintained mainly by one developer, so organizations that need long-term support guarantees may prefer a project with a larger team, such as Jitsi Meet.
