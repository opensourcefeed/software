---
layout: software
title: "Quant-UX"
slug: quant-ux
tagline: "Open source prototyping and usability testing tool"
type: open-source
license: GPL-3.0
website: https://quant-ux.com
developer: "Klaus Schaefers"
repository: https://github.com/KlausSchaefers/quant-ux
platforms: [Web]
category: design
self_hostable: true
logo: /assets/images/software/quant-ux.svg
alternative_to:
  - figma
description: "Quant-UX is a free, open source tool for building clickable prototypes and running usability tests, with usage analytics, hosted or self-hosted."
last_modified_at: 2026-12-14
faq:
  - question: "Is Quant-UX free?"
    answer: "Yes. The hosted version at quant-ux.com is free to use, and the source code is available under the GPL-3.0 for self-hosting."
  - question: "Can I self-host Quant-UX?"
    answer: "Yes. The repository includes Docker and Docker Compose configurations for running the front end and its backend on your own server."
  - question: "Is Quant-UX a replacement for Figma?"
    answer: "Partly. It covers building clickable prototypes and testing them with users, but its visual design tools are simpler than Figma's. Many teams design in another tool and use Quant-UX for prototyping and research."
---

## Overview

Quant-UX is an open source prototyping and user research tool developed by Klaus Schaefers. It combines a browser-based editor for building interactive prototypes with built-in usability testing: you share a prototype link with test participants, and Quant-UX records how they move through it.

The recorded interactions feed into analytics views, so a team can see where people hesitate or drop off before any code is written. The project is built with Vue.js, runs in the browser, and can be used at quant-ux.com or deployed on your own infrastructure.

## Is Quant-UX Open Source?

Yes. Quant-UX is released under the GPL-3.0, and the front end is on [GitHub](https://github.com/KlausSchaefers/quant-ux), with the backend in a companion repository (qux-java, MIT-licensed).

## Key Features

- **Interactive prototypes**: screens, widgets, links, and transitions for clickable mockups
- **Usability testing**: tasks defined for participants to complete, shared through links or QR codes for testing on phones
- **Interaction recording**: each tester's clicks and path through the prototype are captured
- **Analytics**: views that summarize how testers completed each task and where they dropped off
- **A/B testing**: comparing variants of a design with different groups of testers
- **Self-hosting**: Docker and Docker Compose setups for running a private instance

## Use Cases

- **Validating designs early**: testing a flow with real users before development starts
- **UX research**: running unmoderated usability studies without a separate testing service
- **Interactive demos**: clickable product walkthroughs for stakeholders
- **Teaching UX**: courses that need a free tool covering both prototyping and testing

## Who It's For

Quant-UX is for designers, product managers, and researchers who want prototyping and usability testing in a single open source tool. Its visual design tools are basic compared with dedicated interface design apps, and it is maintained by a small team, so it works best alongside a design tool such as Penpot rather than as a complete replacement for one.
