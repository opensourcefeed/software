---
layout: software
title: "Zrythm"
slug: zrythm
tagline: "Modern open source DAW with automation-focused editing"
type: open-source
license: AGPL-3.0
license_note: "Source code is AGPL-3.0. The free official installer is limited to 25 tracks; paid installers remove the limit and fund development."
website: https://www.zrythm.org
developer: "Alexandros Theodotou and contributors"
repository: https://github.com/zrythm/zrythm
latest_version: "1.0.0"
version_tag: '^v(\d+\.\d+\.\d+)$'
version_checked_at: 2026-12-14
platforms: [Linux, Windows, macOS]
category: audio-editing
logo: /assets/images/software/zrythm.svg
alternative_to:
  - fl-studio
  - ableton-live
description: "Zrythm is an AGPL-3.0 digital audio workstation with a modern interface, flexible automation, MIDI and audio editing, and plugin support for electronic music."
last_modified_at: 2026-12-14
faq:
  - question: "Is Zrythm free?"
    answer: "The source code is free and open source under the AGPL-3.0. The official free installer is limited to 25 tracks, and paid installers remove that limit to fund development. Some Linux distributions also package Zrythm."
  - question: "Is Zrythm stable?"
    answer: "Zrythm 1.0 was released in 2024. Linux is its primary platform, and Windows and macOS builds have historically been less mature. Version 2, a rewrite of the interface in Qt, is in alpha testing."
  - question: "What plugins does Zrythm support?"
    answer: "Zrythm hosts LV2, VST2, VST3, and other plugin formats, depending on the platform and build."
---

## Overview

Zrythm is an open source digital audio workstation created by Alexandros Theodotou. It aims to combine a modern, approachable interface with powerful editing and automation, and is aimed mainly at electronic music production. Version 1.0 was released in 2024, and development continues on version 2.0, which moves the interface from GTK to Qt.

Zrythm supports both MIDI and audio tracks, a piano roll, audio and MIDI editing, and a mixer with sends and grouping. It is designed so that almost any parameter can be automated, and it hosts third-party instruments and effects in common plugin formats.

## Is Zrythm Open Source?

Yes. Zrythm is released under the AGPL-3.0, and the source is on [GitHub](https://github.com/zrythm/zrythm). The project funds development by selling official installers; the free installer has a 25-track limit, while building from source or using distribution packages is also possible.

## Key Features

- **MIDI and audio tracks**: recording, editing, and arranging in one timeline
- **Piano roll and audio editor**: note editing and audio clip operations
- **Flexible automation**: automation curves for almost any parameter
- **Plugin hosting**: LV2, VST2, VST3, and more
- **Mixer**: routing, sends, and groups
- **Chord and scale tools**: chord pads and scale helpers for composition

## Use Cases

- **Electronic music production**: synth-driven composition with detailed automation
- **Linux music studios**: a modern DAW for Linux-based setups
- **Learning production on open source tools**: a full DAW without proprietary licenses

## Who It's For

Zrythm is for producers, especially on Linux, who want a modern open source DAW built for electronic music. It is younger and smaller than commercial DAWs, so plugin compatibility and stability on Windows and macOS should be tested before relying on it for important projects.
