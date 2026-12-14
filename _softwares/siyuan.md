---
layout: software
title: "SiYuan"
slug: siyuan
tagline: "Local-first, block-based knowledge base with bidirectional links"
type: open-source
license: AGPL-3.0
website: https://b3log.org/siyuan
developer: "B3log"
repository: https://github.com/siyuan-note/siyuan
latest_version: "3.9.0"
version_checked_at: 2026-12-14
platforms: [Windows, macOS, Linux, Android, iOS, Docker]
category: note-taking
self_hostable: true
logo: /assets/images/software/siyuan.svg
alternative_to:
  - obsidian
  - notion
description: "SiYuan is a free, AGPL-3.0, local-first note-taking app with block references, bidirectional links, databases, and end-to-end encrypted sync."
last_modified_at: 2026-12-14
faq:
  - question: "Does SiYuan store notes as Markdown files?"
    answer: "No. SiYuan keeps notes in its own block-based data files in a local workspace folder. It can import and export Markdown, but it does not edit a folder of plain .md files the way Obsidian does."
  - question: "How does SiYuan sync between devices?"
    answer: "Through SiYuan's own cloud service or your own S3-compatible or WebDAV storage, with end-to-end encryption. Some sync options require a paid membership."
  - question: "Can I self-host SiYuan?"
    answer: "Yes. SiYuan can run as a server from the official Docker image and be used from a web browser."
---

## Overview

SiYuan is an open source, local-first personal knowledge management app developed by B3log, a team based in China. It is built around blocks: every paragraph, heading, list item, or image is a block that can be referenced, embedded, or queried from anywhere else in the knowledge base. Notes are organized in notebooks and documents, with bidirectional links and a graph view for exploring connections.

Data lives in a local workspace on your device. SiYuan stores notes in its own block-based format rather than plain Markdown files, which enables block-level references and queries but means you work with notes through SiYuan or its export features. Desktop and mobile apps are available, and the same software can run as a self-hosted server accessed through a browser.

## Is SiYuan Open Source?

Yes. SiYuan is released under the AGPL-3.0, and the source is on [GitHub](https://github.com/siyuan-note/siyuan). The developers fund the project through optional paid memberships that add cloud sync and other services.

## Key Features

- **Block references and embeds**: link to or embed any paragraph or heading, not just whole pages
- **Bidirectional links and graph view**: backlinks and a visual map of connected notes
- **Databases**: table-style views of blocks with custom attributes
- **Markdown-style editing**: a WYSIWYG editor with Markdown shortcuts, math, and diagrams
- **PDF annotation**: highlight PDFs and link annotations to notes
- **Flashcards**: spaced-repetition review of selected blocks
- **Encrypted sync**: end-to-end encrypted sync through the official service, S3, or WebDAV
- **Plugins and themes**: a marketplace of community extensions

## Use Cases

- **Personal knowledge base**: research notes connected at the block level
- **Study and learning**: notes with flashcards and PDF annotations in one place
- **Self-hosted notes**: a browser-accessible knowledge base on your own server

## Who It's For

SiYuan is for people who want a feature-rich, local-first knowledge base with block references, databases, and flashcards in one app. Users who want their notes to remain a plain folder of Markdown files that other editors can open directly should choose a Markdown-based app instead.
