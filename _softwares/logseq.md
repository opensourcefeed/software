---
layout: software
title: "Logseq"
slug: logseq
tagline: "Open source outliner for notes and knowledge graphs"
type: open-source
license: AGPL-3.0
website: https://logseq.com
developer: "Logseq"
repository: https://github.com/logseq/logseq
latest_version: "2.0.4"
version_checked_at: 2026-12-14
platforms: [Windows, macOS, Linux, Android, iOS]
category: note-taking
logo: /assets/images/software/logseq.svg
alternative_to:
  - notion
  - obsidian
  - onenote
description: "Logseq is a free, open source outliner for linked notes, journals, and knowledge graphs, storing each graph in a local database since version 2.0."
last_modified_at: 2026-12-14
---

## Overview

Logseq began as an open source project focused on outliner-style note-taking, drawing inspiration from tools like Roam Research and TiddlyWiki, and for most of its history it stored notes as ordinary Markdown or Org-mode files on the user's device. Version 2.0 changed that: the main app now keeps each graph in a local database (a `db.sqlite` file on desktop) rather than as files on disk. Notes stay local-first and can be exported as Markdown, but the files are no longer the live, hand-editable source of the graph, and Org-mode is no longer supported. In exchange, database graphs add typed properties, tags that work like object types, and scripts that can write to the graph, not only read it.

The earlier file-based app continues separately as **Logseq OG**, maintained in its own repository for users who want to keep a folder of Markdown or Org files that any editor or file-sync tool can work with. Existing file graphs can stay in Logseq OG or be imported into a 2.0 database graph.

The project is released under the AGPL-3.0 license and is developed openly, with a company (Logseq Inc.) funding core development while keeping the client free to use. Its outliner model — every line is a bullet that can be collapsed, referenced, and linked — combined with automatic backlinks makes it well suited to networked note-taking, journaling, and building a personal knowledge graph, though it lacks the structured relational databases and polished template ecosystem Notion offers.

## Key Features

- **Local-first storage** — Graphs stored in a local database on your device, with Markdown export (file-based storage continues in Logseq OG)
- **Outliner structure** — Every note is built from nested, collapsible bullets
- **Bi-directional linking** — Automatic backlinks between pages that reference each other
- **Daily journal** — A running daily notes page as the default entry point
- **Knowledge graph view** — Visualize connections between notes
- **Plugin ecosystem** — Community plugins for extending functionality
- **Optional sync** — Logseq's own sync service is optional; local graphs work without an account

## Use Cases

- **Personal knowledge management** — Building a linked, searchable second brain
- **Daily journaling** — Quick daily notes that link to broader topics over time
- **Privacy-conscious note-taking** — Keeping notes on your own device instead of in a vendor's cloud
- **Researchers and writers** — Organizing ideas through backlinks rather than folders

## Who It's For

Logseq is for people who want Notion-style networked note-taking without giving up ownership of their data. It suits privacy-conscious users and researchers who want their notes stored locally; anyone who specifically needs a folder of plain Markdown files should use Logseq OG or a file-based editor instead. Teams needing Notion's structured databases and collaboration polish may find it a bigger adjustment.
