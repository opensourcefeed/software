---
layout: software
title: "Excalidraw"
slug: excalidraw
tagline: "Open source whiteboard for hand-drawn style diagrams and wireframes"
type: open-source
license: MIT
website: https://excalidraw.com
developer: "Excalidraw"
repository: https://github.com/excalidraw/excalidraw
platforms: [Web]
category: design
self_hostable: true
logo: /assets/images/software/excalidraw.svg
alternative_to:
  - figma
description: "Excalidraw is a free, MIT-licensed virtual whiteboard for sketching hand-drawn style diagrams and wireframes, with end-to-end encrypted live collaboration."
last_modified_at: 2026-12-14
faq:
  - question: "Is Excalidraw free?"
    answer: "Yes. The editor at excalidraw.com is free and needs no account. Excalidraw+ is an optional paid hosted plan that adds workspaces and saved scenes for teams."
  - question: "Can I self-host Excalidraw?"
    answer: "Yes. The project publishes a Docker image for the editor. Live collaboration needs the separate excalidraw-room server as well."
  - question: "Is Excalidraw collaboration private?"
    answer: "Collaboration sessions and shareable links on excalidraw.com are end-to-end encrypted; the encryption key is part of the link and is not sent to the server."
---

## Overview

Excalidraw is an open source virtual whiteboard that renders shapes, arrows, and text in a deliberately hand-drawn style. It was started in January 2020 by Christopher Chedeau and grew quickly into one of the most widely used open source drawing tools, with a large contributor base on GitHub. The editor runs entirely in the browser at excalidraw.com without an account, and drawings are saved locally unless you choose to share them.

The same editor is published as a React component on npm, which is why Excalidraw appears inside other products, including note-taking apps and documentation tools. Scenes are stored in a JSON-based `.excalidraw` format and can be exported to PNG or SVG, with the option to embed the scene data so the image can be reopened and edited later.

## Is Excalidraw Open Source?

Yes. The editor is released under the MIT license and the source is on [GitHub](https://github.com/excalidraw/excalidraw). Excalidraw+, the paid hosted service for teams, is a separate commercial offering built on top of the open source editor; the free editor at excalidraw.com does not require it.

## Key Features

- **Hand-drawn style**: shapes, arrows, and text with a sketch-like look that signals "draft" rather than final design
- **Live collaboration**: real-time sessions with shared cursors, end-to-end encrypted
- **Shape libraries**: community libraries of reusable components, including UI wireframe kits
- **Arrow binding**: arrows attach to shapes and follow them when they move
- **Export**: PNG and SVG export, optionally with the editable scene embedded
- **Embeddable**: available as a React component for use inside other applications
- **Local-first**: works without an account and keeps drawings in the browser by default

## Use Cases

- **Low-fidelity wireframes**: quick screen sketches before detailed design work starts
- **Team whiteboarding**: brainstorming, retrospectives, and planning sessions
- **Technical diagrams**: architecture and flow diagrams for documentation
- **Teaching and explaining**: informal diagrams for talks, blog posts, and tutorials

## Who It's For

Excalidraw is for teams and individuals who need a fast, shared canvas for sketches and diagrams. It is not a high-fidelity interface design tool: there are no components with variants, auto layout, or prototyping links. It fits best as an open source replacement for whiteboard-style tools, alongside a dedicated design tool for final screens.
