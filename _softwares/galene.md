---
layout: software
title: "Galène"
slug: galene
tagline: "Lightweight, self-hosted videoconference server for lectures and meetings"
type: open-source
license: MIT
website: https://galene.org
developer: "Juliusz Chroboczek and contributors"
repository: https://github.com/jech/galene
latest_version: "1.2.2"
version_tag: '^galene-(\d+\.\d+(?:\.\d+)?)$'
version_checked_at: 2026-12-14
platforms: [Linux, Web]
category: video-conferencing
self_hostable: true
logo: /assets/images/software/galene.svg
alternative_to:
  - google-meet
  - zoom
description: "Galène is a free, MIT-licensed, low-resource videoconference server and web client, easy to host and used by universities for lectures and meetings."
last_modified_at: 2026-12-14
faq:
  - question: "Is Galène end-to-end encrypted?"
    answer: "No. Traffic is encrypted between each participant and the server, but the server can in principle access the media. For the best privacy, run your own Galène server."
  - question: "How much hardware does Galène need?"
    answer: "Very little compared with most conferencing servers. Galène is a single Go program with no database, designed to run efficiently on modest hardware."
  - question: "Who uses Galène?"
    answer: "It has been used in production at Université de Paris and Sorbonne Université for lectures, practicals, seminars, and staff meetings, and to host conferences including LibrePlanet 2024."
---

## Overview

Galène is an open source videoconference system, made up of a server and a web client, written by Juliusz Chroboczek. It was originally designed for university lectures, conferences, and student tutorials, and also works for ordinary meetings. Its main goals are low resource use and easy administration: the server is a single Go program configured with plain files, with no database to maintain.

Galène has been used in production at Université de Paris and Sorbonne Université and to host academic and community conferences. Its development has been supported by Nexedi and later by the NLnet Foundation's NGI0 Core program.

## Is Galène Open Source?

Yes. Galène is released under the MIT license, and the source is on [GitHub](https://github.com/jech/galene). There is no paid edition or official hosted service; you run your own server, manually or through packaging such as YunoHost.

## Key Features

- **Low resource use**: a single Go binary that handles many participants on modest hardware
- **Browser client**: participants join from a web browser
- **Groups and permissions**: groups defined in configuration files, with presenter and observer roles
- **Screen sharing and file sharing**: share screens and send files during a session
- **Recording**: server-side recording of sessions
- **Simple deployment**: no database; build with Go or install through YunoHost

## Use Cases

- **Lectures and seminars**: one or a few presenters with many listeners
- **University courses and tutorials**: classes on infrastructure the institution controls
- **Conferences**: talks streamed to remote attendees
- **Small self-hosted meetings**: video calls on a low-cost server

## Who It's For

Galène is for administrators who want a lightweight, easy-to-maintain video server, especially for teaching and presentations. Its web interface is plainer than commercial meeting apps, and it does not offer end-to-end encryption, calendar integration, or a large feature set, so it suits people who value simplicity and efficiency over extras.
