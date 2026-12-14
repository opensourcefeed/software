---
layout: software
title: "Trilium Notes"
slug: trilium
tagline: "Hierarchical note-taking app for large personal knowledge bases"
type: open-source
license: AGPL-3.0
website: https://triliumnotes.org
developer: "TriliumNext community"
repository: https://github.com/TriliumNext/Trilium
latest_version: "0.108.1"
version_checked_at: 2026-12-14
platforms: [Windows, macOS, Linux, Web]
category: note-taking
self_hostable: true
logo: /assets/images/software/trilium.svg
alternative_to:
  - obsidian
  - onenote
description: "Trilium Notes is a free, AGPL-3.0 note app for large knowledge bases, with a note tree, rich text and code notes, scripting, and a self-hosted sync server."
last_modified_at: 2026-12-14
faq:
  - question: "What happened to TriliumNext?"
    answer: "Trilium was created by zadam, who later handed the original repository to the community TriliumNext team. The project has since returned to the Trilium Notes name and is developed in the TriliumNext/Trilium repository."
  - question: "Does Trilium sync between computers?"
    answer: "Yes. You run a Trilium server, on your own machine or VPS, and desktop installations sync with it. The server also provides a web interface you can use from a browser."
  - question: "Is there a Trilium mobile app?"
    answer: "There is no official native mobile app, but a self-hosted Trilium server has a mobile-friendly web interface, and third-party clients exist."
---

## Overview

Trilium Notes is an open source, hierarchical note-taking application designed for building large personal knowledge bases. It was created by the developer known as zadam and is now developed by the community TriliumNext team, who received the original repository and returned the project to its Trilium Notes name.

Notes are arranged in a tree of any depth, and a single note can appear in several places in the tree at once. Trilium supports rich-text notes, code notes with syntax highlighting, canvases, mind maps, and relation maps, and it can be extended with JavaScript scripts that run inside the app. The desktop app stores notes locally in a database, and an optional self-hosted server provides sync and browser access.

## Is Trilium Notes Open Source?

Yes. Trilium Notes is released under the AGPL-3.0, and the source is on [GitHub](https://github.com/TriliumNext/Trilium). There is no paid edition.

## Key Features

- **Note tree with cloning**: unlimited hierarchy, with one note able to live in several places
- **Rich text and code notes**: a WYSIWYG editor plus code notes with syntax highlighting
- **Visual notes**: canvases, mind maps, relation maps, and diagrams
- **Protected notes**: selected notes encrypted with a password
- **Note versioning**: automatic revision history for notes
- **Scripting**: JavaScript automation and custom widgets inside the app
- **Self-hosted sync server**: sync between devices and access from a browser
- **Markdown import and export**: move notes in and out as Markdown

## Use Cases

- **Large personal knowledge bases**: thousands of notes organized in a deep hierarchy
- **Technical notes**: code snippets, documentation, and runbooks
- **Self-hosted note server**: notes available from any browser on your own infrastructure

## Who It's For

Trilium Notes is for people who prefer a structured, hierarchical knowledge base and like to customize their tools with scripts. It stores notes in a database rather than as plain Markdown files, and there is no official native mobile app, so it suits desktop-centric users who are comfortable running a small server for sync.
