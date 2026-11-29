---
layout: software
title: "Audacious"
slug: audacious
tagline: "Lightweight open source audio player with an optional Winamp-style interface"
type: open-source
license: BSD-2-Clause
license_note: "The core player is licensed under the BSD 2-Clause License. Plugins are distributed separately in the audacious-plugins package, and some carry their own licenses."
website: https://audacious-media-player.org
developer: "Audacious developers"
repository: https://github.com/audacious-media-player/audacious
latest_version: "4.6.2"
version_checked_at: 2026-11-29
version_tag: '^audacious-(\d+\.\d+(?:\.\d+)?)$'
platforms: [Linux, Windows, macOS, BSD]
category: media-player
logo: /assets/images/software/audacious.svg
alternative_to:
  - winamp
description: "Audacious is a free, open source audio player for Linux, Windows, and macOS with a Qt or GTK interface and a Winamp Classic mode that loads skins."
last_modified_at: 2026-11-29
---

## Overview

Audacious is a lightweight desktop audio player descended from XMMS, the Winamp-inspired Unix player that first appeared in 1997. XMMS was ported to GTK 2 as Beep Media Player (BMP), and Audacious grew out of that code in the mid-2000s; the project describes itself as having more than 20 years of continuous development from the original XMMS base. The core player is released under the BSD 2-Clause License, with source on GitHub.

Audacious uses Qt 6 by default, with GTK 3 as an alternative toolkit. Both builds offer two interfaces: a modern single-window layout with tabbed playlists, and a Winamp Classic interface that loads Winamp 2 skins. Release 4.6.2 (October 2026) brought the Qt version of the Winamp interface to feature parity with GTK, including a skin selector and drag-and-drop skin installation. It is packaged by most Linux distributions and BSDs, ships an installer for 64-bit Windows 10 and later, and is available for macOS through Homebrew.

## Key Features

- **Winamp Classic interface** — An optional skinned main window, equalizer, and playlist that load Winamp 2 skins
- **Modern Qt and GTK interfaces** — A single-window layout with tabbed playlists, library search, and a file browser
- **Broad format support** — Plays common lossy and lossless formats, audio CDs, and internet radio streams through its plugin set
- **Equalizer and effects** — A graphical equalizer plus effect plugins for dynamic range compression, crossfade, and more
- **Plugin system** — Plugins add lyrics, a VU meter, visualizations, playback history, scrobbling, and other functions
- **Desktop integration** — MPRIS media controls on Linux, native Wayland support, and a Now Playing integration on macOS

## Use Cases

- **Former Winamp users on Linux** — Recreating the classic Winamp look with skins on a Linux desktop
- **Users of older or low-power hardware** — Playing large music libraries with low memory and CPU use
- **Playlist-oriented listeners** — Managing multiple playlists of local files without a heavy library database

## Who It's For

Audacious is for people who want a fast, uncomplicated music player for local files, with the option of a Winamp-style skinned interface. It is free and open source, and is best supported on Linux and BSD, where it is available from distribution repositories.
