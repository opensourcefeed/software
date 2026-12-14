---
layout: software
title: "Stirling-PDF"
slug: stirling-pdf
tagline: "Self-hosted web toolkit for merging, splitting, converting, and OCR of PDFs"
type: open-source
license: MIT
license_note: "Open core: the main application is MIT-licensed, while some team, SSO, and enterprise features are in separately licensed proprietary components sold as paid plans."
website: https://stirlingpdf.com
developer: "Stirling PDF Inc."
repository: https://github.com/Stirling-Tools/Stirling-PDF
platforms: [Docker, Web]
category: pdf-tools
self_hostable: true
logo: /assets/images/software/stirling-pdf.svg
alternative_to:
  - adobe-acrobat
description: "Stirling-PDF is a self-hosted, MIT-licensed web app for merging, splitting, converting, compressing, signing, and OCR of PDF files on your own server."
last_modified_at: 2026-12-14
faq:
  - question: "Is Stirling-PDF free?"
    answer: "The core application is free and open source under the MIT license and includes the PDF tools. Paid plans add features for larger teams, such as advanced single sign-on, auditing, and enterprise user management."
  - question: "Do my files leave my server with Stirling-PDF?"
    answer: "No. When you self-host it, documents are processed on your own server, which is the main reason organizations use it instead of online PDF services."
  - question: "How do I install Stirling-PDF?"
    answer: "The usual route is the official Docker image; the project's documentation also covers other installation methods."
---

## Overview

Stirling-PDF is an open source, browser-based toolkit for working with PDF files that you host yourself. It began as a community project on GitHub and is now developed by Stirling PDF Inc. Instead of uploading documents to an online PDF service, users open the Stirling-PDF web interface on their own server and run operations there, so files stay within the organization.

It bundles dozens of PDF operations in one interface, including merging, splitting, rotating, compressing, converting to and from other formats, adding or removing passwords, signing, redacting, and running OCR to make scanned documents searchable. Operations can also be chained into automated pipelines and called through an API.

## Is Stirling-PDF Open Source?

Yes, as an open-core project. The main application is released under the MIT license, with source on [GitHub](https://github.com/Stirling-Tools/Stirling-PDF). Certain directories containing team and enterprise features are under separate proprietary licenses and are unlocked with a paid plan; the PDF tools themselves are available in the free version.

## Key Features

- **Page operations**: merge, split, rotate, reorder, and remove pages
- **Conversion**: PDF to and from images, Office formats, HTML, and more
- **OCR**: make scanned PDFs searchable
- **Security**: add or remove passwords, sign, and redact documents
- **Compression and repair**: reduce file size and fix damaged PDFs
- **Pipelines and API**: chain operations and automate them through a REST API
- **Self-hosting**: run privately with Docker

## Use Cases

- **Replacing online PDF services**: process sensitive documents without uploading them to third parties
- **Office-wide PDF tools**: one web app for a whole team instead of per-seat Acrobat licenses
- **Document automation**: batch conversion and OCR through the API

## Who It's For

Stirling-PDF is for organizations and home-lab users who want a broad set of PDF tools on their own server. It is not a desktop reader or annotation app, so it is usually paired with a PDF viewer such as Okular.
