---
layout: software
title: "CryptPad"
slug: cryptpad
tagline: "End-to-end encrypted collaborative office suite"
type: open-source
license: AGPL-3.0
website: https://cryptpad.org
developer: "XWiki SAS and the CryptPad team"
repository: https://github.com/cryptpad/cryptpad
latest_version: "2026.10.2"
version_checked_at: 2026-12-14
platforms: [Web, Docker]
category: office-suite
self_hostable: true
logo: /assets/images/software/cryptpad.svg
alternative_to:
  - microsoft-office
description: "CryptPad is a free, AGPL-3.0 collaborative office suite in the browser with end-to-end encryption for documents, spreadsheets, presentations, and forms."
last_modified_at: 2026-12-14
faq:
  - question: "Can the CryptPad server read my documents?"
    answer: "No. Documents are encrypted in your browser before they are sent, so the server stores only encrypted data. This also means a lost password cannot be recovered by the server operator."
  - question: "Do I need to self-host CryptPad?"
    answer: "No. You can use the flagship instance at cryptpad.fr or another public instance, or self-host it on your own server."
  - question: "Does CryptPad open Word and Excel files?"
    answer: "Yes. Its document, spreadsheet, and presentation editors are based on ONLYOFFICE and can import and export Office formats such as .docx, .xlsx, and .pptx."
---

## Overview

CryptPad is an open source, browser-based collaboration suite in which every document is end-to-end encrypted. It is developed by the CryptPad team at XWiki SAS in Paris, with funding from public research and innovation grants as well as user donations and subscriptions. Editing happens in the browser, and the server only stores and relays encrypted data, so the people running the server cannot read document contents.

Alongside its own rich-text editor, CryptPad integrates editors based on ONLYOFFICE for documents, spreadsheets, and presentations, and adds forms, kanban boards, a whiteboard, code and Markdown editors, and shared drives. People can work together in real time and share documents through links or within teams.

## Is CryptPad Open Source?

Yes. CryptPad is released under the AGPL-3.0, and the source is on [GitHub](https://github.com/cryptpad/cryptpad). The flagship instance at cryptpad.fr offers free accounts with paid plans for more storage, and anyone can run their own instance.

## Key Features

- **End-to-end encryption**: documents are encrypted in the browser and unreadable to the server
- **Office editors**: documents, spreadsheets, and presentations based on ONLYOFFICE
- **Rich text, code, and Markdown**: lightweight editors for notes and technical writing
- **Forms**: encrypted surveys and polls
- **Kanban and whiteboard**: planning boards and freehand drawing
- **Real-time collaboration**: shared editing with teams, contacts, and share links
- **Self-hosting**: run a private instance for an organization

## Use Cases

- **Confidential collaboration**: documents for journalists, activists, legal teams, or HR
- **Privacy-focused organizations**: a Google Workspace-style suite without exposing content to the host
- **Teams without Microsoft accounts**: shared office files in the browser

## Who It's For

CryptPad is for people and organizations that want collaborative office tools where the server cannot read their content. Encryption makes some features slower or more limited than in Microsoft 365 or Google Docs, and lost passwords cannot be recovered, so it suits users for whom privacy is the priority.
