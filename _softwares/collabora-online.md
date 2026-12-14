---
layout: software
title: "Collabora Online"
slug: collabora-online
tagline: "Self-hosted online office suite based on LibreOffice"
type: open-source
license: MPL-2.0
license_note: "The source code is MPL-2.0. Collabora Productivity sells supported enterprise builds; the free CODE edition is aimed at home users and testing."
website: https://www.collaboraonline.com
developer: "Collabora Productivity"
repository: https://github.com/CollaboraOnline/online
platforms: [Linux, Docker, Web]
category: office-suite
self_hostable: true
logo: /assets/images/software/collabora-online.svg
alternative_to:
  - microsoft-office
description: "Collabora Online is an MPL-2.0 online office suite built on LibreOffice, for collaborative document, spreadsheet, and presentation editing on your own server."
last_modified_at: 2026-12-14
faq:
  - question: "Is Collabora Online the same as LibreOffice?"
    answer: "It uses LibreOffice's core for rendering and file-format handling, but runs on a server and is edited in the browser, with real-time collaboration."
  - question: "Is Collabora Online free?"
    answer: "The source code is open source under the MPL-2.0, and the Collabora Online Development Edition (CODE) is free to self-host. Collabora Productivity sells supported enterprise versions."
  - question: "What does Collabora Online integrate with?"
    answer: "It is usually connected to a file platform such as Nextcloud (where it powers Nextcloud Office), ownCloud, Seafile, or a similar system that stores the documents."
---

## Overview

Collabora Online is an open source online office suite developed by Collabora Productivity, a major contributor to LibreOffice. It runs the LibreOffice core on a server and presents documents, spreadsheets, and presentations in a web browser, so several people can edit the same file at once without installing desktop software.

Collabora Online does not store files itself. It connects to a document platform through the WOPI protocol, most commonly Nextcloud, where it is offered as Nextcloud Office. Because it shares LibreOffice's engine, it handles OpenDocument formats natively and opens and saves Microsoft Office formats such as .docx, .xlsx, and .pptx.

## Is Collabora Online Open Source?

Yes. Collabora Online is released under the MPL-2.0, and the source is on [GitHub](https://github.com/CollaboraOnline/online). The free Collabora Online Development Edition (CODE) is intended for home use and evaluation; organizations can buy supported builds with long-term maintenance from Collabora Productivity.

## Key Features

- **Browser-based editing**: documents, spreadsheets, and presentations in the browser
- **Real-time collaboration**: several users editing the same file with comments and change tracking
- **LibreOffice engine**: the same rendering and format filters as LibreOffice desktop
- **Office format support**: opens and saves .docx, .xlsx, and .pptx as well as OpenDocument
- **File platform integration**: works with Nextcloud, ownCloud, Seafile, and other WOPI hosts
- **Self-hosting**: deployable with Docker or Linux packages on your own server

## Use Cases

- **Self-hosted Google Docs or Microsoft 365 replacement**: collaborative editing on your own infrastructure
- **Nextcloud deployments**: in-browser office editing for files stored in Nextcloud
- **Public sector and regulated organizations**: office collaboration with data kept on premises

## Who It's For

Collabora Online is for organizations that want browser-based, collaborative office editing on servers they control, usually alongside Nextcloud or a similar file platform. It needs a server to run, so individuals who only want desktop office apps are better served by LibreOffice itself.
