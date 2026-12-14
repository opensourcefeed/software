---
layout: software
title: "Webamp"
seo_title: "Webamp: Winamp 2 Recreated in Your Web Browser"
slug: webamp
tagline: "Open source reimplementation of Winamp 2 that runs in the web browser"
type: open-source
license: MIT
website: https://webamp.org
developer: "Jordan Eldredge and contributors"
repository: https://github.com/captbaritone/webamp
latest_version: "2.3.1"
version_checked_at: 2026-11-29
version_tag: '^v(\d+\.\d+\.\d+)$'
platforms: [Web]
category: media-player
logo: /assets/images/software/webamp.png
alternative_to:
  - winamp
description: "Webamp is a free, open source recreation of Winamp 2 in HTML5 and JavaScript that runs in the browser, loads classic skins, and can be embedded on websites."
last_modified_at: 2026-11-29
---

## Overview

Webamp is a reimplementation of the Winamp 2 interface in HTML5 and JavaScript, created by Jordan Eldredge and released under the MIT License. It recreates Winamp's main window, equalizer, and playlist editor, including their behavior when dragged and docked together, and renders classic Winamp skins without any Winamp code. It runs in current versions of Chrome, Edge, Firefox, and Safari; there is nothing to install to use the demo at webamp.org.

Webamp is also published as an npm package, so developers can embed a working Winamp-style player on their own websites and control it through a JavaScript API. The same project maintains the Winamp Skin Museum, a searchable online archive of classic Winamp skins that previews each one in Webamp. Its MilkDrop visualizer uses Butterchurn, a WebGL implementation of MilkDrop 2.

## Key Features

- **Classic skin support** — Loads Winamp 2 skin files (.wsz), including those browsed from the Winamp Skin Museum
- **Faithful interface** — Main window, 10-band equalizer, and playlist editor that can be moved, docked, and shaded as in Winamp 2
- **MilkDrop visualizations** — MilkDrop 2 presets rendered with WebGL through Butterchurn
- **Local file playback** — Opens audio files from the user's computer for playback in the browser
- **Embeddable library** — An npm and CDN package with configuration options and methods for adding Webamp to any web page

## Use Cases

- **Nostalgic listeners** — Using a Winamp 2-style player on any operating system without installing software
- **Web developers** — Embedding a skinnable audio player on a personal site or project page
- **Skin collectors and archivists** — Previewing and browsing classic Winamp skins through the Winamp Skin Museum

## Who It's For

Webamp is for people who want the Winamp 2 look and feel in a browser, and for developers who want to embed it on a website. It is free and open source, but it is not a full desktop music manager: there is no persistent media library, and playback depends on the browser's audio format support.
