---
layout: software
title: "Qmmp"
slug: qmmp
tagline: "Qt-based audio player with Winamp skin support and a plugin architecture"
type: open-source
license: GPL-2.0-or-later
website: https://qmmp.ylsoftware.com
developer: "Ilya Kotov and the Qmmp Development Team"
repository: https://svn.code.sf.net/p/qmmp-dev/code/
latest_version: "2.4.3"
version_checked_at: 2026-11-29
platforms: [Linux, Windows, BSD]
category: media-player
logo: /assets/images/software/qmmp.svg
alternative_to:
  - winamp
description: "Qmmp is a free, open source Qt audio player for Linux and Windows that looks like Winamp, loads classic Winamp skins, and is extended through plugins."
last_modified_at: 2026-11-29
---

## Overview

Qmmp (Qt-based Multimedia Player) is an audio player written in C++ with the Qt toolkit, first released in 2007 and led by developer Ilya Kotov. Its default skinned interface follows the layout of Winamp 2 and XMMS, with a main window, equalizer, and playlist, and it loads classic Winamp skin files. A second interface, Simple UI, provides a conventional single-window Qt layout for users who prefer a standard desktop look.

Qmmp is licensed under GPL-2.0-or-later, and its source code is kept in a Subversion repository on SourceForge. The 2.x series targets Qt 6. Linux distributions package it widely, Windows builds are published on the project website, and FreeBSD is also supported. An optional Qmmp Plugin Pack adds further decoders and features maintained alongside the main player.

## Key Features

- **Winamp-style skinned interface** — Loads classic Winamp skins and can be made to look like Winamp 2.x, with docking main, equalizer, and playlist windows
- **Simple UI mode** — An alternative single-window Qt interface for a standard desktop layout
- **Format support** — Plays MP3, AAC, Ogg Vorbis, Opus, FLAC, and other formats, with CUE sheet support and ReplayGain
- **Equalizer and visualizations** — A built-in equalizer and visualization plugins, including projectM (MilkDrop-compatible) and Goom
- **Plugin architecture** — Input, output, effect, visualization, and general plugins; the Plugin Pack adds APE, tracker module, and MIDI decoding and YouTube audio playback
- **Cover art and metadata** — Displays embedded or sidecar album art and handles multiple artist tags per track

## Use Cases

- **Former Winamp users on Linux** — Running a Winamp-like player and classic skins on a Linux desktop
- **KDE and Qt desktop users** — Using a player built on the same toolkit as their desktop environment
- **Users who want a small, low-resource player** — Playing local music files without a heavy library manager

## Who It's For

Qmmp is for Linux and Windows users who want a lightweight, skinnable audio player that resembles Winamp, or a plain Qt player through its Simple UI mode. It is free and open source, with no paid edition.
