---
layout: software
title: "PDF Arranger"
slug: pdfarranger
tagline: "Simple desktop app to merge, split, rotate, and reorder PDF pages"
type: open-source
license: GPL-3.0
website: https://github.com/pdfarranger/pdfarranger
developer: "PDF Arranger contributors"
repository: https://github.com/pdfarranger/pdfarranger
latest_version: "1.14.0"
version_checked_at: 2026-12-14
platforms: [Linux, Windows]
category: pdf-tools
logo: /assets/images/software/pdfarranger.svg
alternative_to:
  - adobe-acrobat
description: "PDF Arranger is a free, GPL-3.0 desktop app for merging, splitting, rotating, cropping, and rearranging PDF pages with a simple drag-and-drop interface."
last_modified_at: 2026-12-14
faq:
  - question: "Can PDF Arranger edit text in a PDF?"
    answer: "No. It works with whole pages: merging files, reordering, rotating, cropping, and deleting pages. For annotations, use a viewer such as Okular or Xournal++."
  - question: "Does PDF Arranger run on macOS?"
    answer: "Official builds are provided for Linux and Windows. On macOS it can be installed through package managers that build it from source, but there is no official app."
---

## Overview

PDF Arranger is a small open source desktop application for reorganizing PDF documents. It shows every page as a thumbnail, and you merge files, reorder pages by dragging, rotate, crop, split, or delete pages, then save the result. It is a community-maintained fork of the older PDF-Shuffler project and is written in Python with GTK, using the pikepdf library for PDF handling.

It is packaged by most major Linux distributions and is also available for Windows. Because it only rearranges pages, it is fast and simple, and it complements a PDF viewer rather than replacing one.

## Is PDF Arranger Open Source?

Yes. PDF Arranger is released under the GPL-3.0, and the source is on [GitHub](https://github.com/pdfarranger/pdfarranger). There is no paid edition.

## Key Features

- **Merge PDFs**: combine several files into one
- **Reorder pages**: drag and drop page thumbnails
- **Rotate, crop, and delete**: page-level adjustments
- **Split documents**: export selected pages to new files
- **Import images**: add image files as pages
- **Document properties**: edit metadata such as title and author

## Use Cases

- **Assembling documents**: combining scans, forms, and attachments into one PDF
- **Cleaning up scans**: rotating and removing pages before sharing
- **Extracting pages**: saving only the pages someone needs

## Who It's For

PDF Arranger is for anyone who needs to reorganize PDF pages quickly on Linux or Windows without an online tool. It does not edit page content or annotate, so it is usually used alongside a PDF reader.
