---
layout: alternative-to
title: "Open Source Alternatives to Zoom"
seo_title: "Zoom Alternatives: 5 Free, Open Source Video Meeting Apps"
slug: zoom
proprietary_slug: zoom
alternatives:
  - slug: jitsi
    best_for: "Everyday video calls with no account to join"
    gains: "Meetings from a link in the browser or mobile apps, with screen sharing, chat, breakout rooms, and no time limit on a self-hosted server."
    trade_offs: "The free meet.jit.si instance requires the meeting creator to sign in, and recording on your own server needs the separate Jibri component."
    migration: "Swap Zoom links in invites for Jitsi room links; add-ons insert Jitsi links into Google Calendar and Outlook events."
  - slug: bigbluebutton
    best_for: "Online classes and training sessions"
    gains: "Teaching tools Zoom lacks out of the box: a multi-user whiteboard, shared notes, polls, and recordings that replay slides and annotations."
    trade_offs: "Needs a dedicated server, and is heavier than necessary for ordinary team calls."
    migration: "Install BigBlueButton or use a hosting provider, then connect it to Moodle, Canvas, or another LMS for scheduling classes."
  - slug: mirotalk
    best_for: "Self-hosted team meetings deployed with Docker"
    gains: "A modern browser meeting app with screen sharing, recording, chat, and a whiteboard, packaged for quick Docker deployment."
    trade_offs: "Maintained mainly by one developer, and no native desktop or mobile apps; participants use the browser."
    migration: "Deploy MiroTalk SFU with Docker Compose and share its room links in place of Zoom meeting IDs."
  - slug: galene
    best_for: "Lectures and webinars on a small, low-cost server"
    gains: "A single, low-resource server suited to one presenter and many listeners, used in production by universities."
    trade_offs: "A plain web interface, no end-to-end encryption, and fewer meeting extras than Zoom."
    migration: "Install Galène on a small Linux server, create groups for recurring meetings or courses, and share their links."
  - slug: nextcloud
    best_for: "Meetings inside a self-hosted collaboration suite"
    gains: "Nextcloud Talk adds video calls, chat, and screen sharing to your Nextcloud server, alongside files and calendars."
    trade_offs: "Larger calls need the separate High Performance Backend, and webinar features are limited."
    migration: "Enable the Talk app on Nextcloud and schedule meetings from Nextcloud Calendar."
description: "Free, open source Zoom alternatives with no time limits when self-hosted: Jitsi Meet, BigBlueButton, MiroTalk, Galène, and Nextcloud Talk."
verdict: "[Jitsi Meet](/software/jitsi/) is the closest open source alternative to Zoom: join from a link with no account, and self-host it if you want. For classes and training, [BigBlueButton](/software/bigbluebutton/) adds whiteboards, polls, and breakout rooms; [MiroTalk](/software/mirotalk/) and [Galène](/software/galene/) are lighter self-hosted options."
last_modified_at: 2026-12-14
faq:
  - question: "What is the best free alternative to Zoom?"
    answer: "[Jitsi Meet](/software/jitsi/). It is free and open source, runs in the browser and on mobile, and can be self-hosted with no meeting time limits."
  - question: "Is there a self-hosted Zoom alternative?"
    answer: "Yes. Jitsi Meet, BigBlueButton, MiroTalk, Galène, and Nextcloud Talk can all run on your own server, so meeting traffic and recordings stay on infrastructure you control."
  - question: "Which open source Zoom alternative is best for teaching?"
    answer: "[BigBlueButton](/software/bigbluebutton/), which is built for online classes and integrates with learning platforms such as Moodle. [Galène](/software/galene/) is a lighter option for lectures."
  - question: "Do open source Zoom alternatives have time limits?"
    answer: "Not when you host them yourself. Limits depend only on your server's capacity."
  - question: "Is Zoom open source?"
    answer: "No. Zoom is proprietary software. See the [Zoom page](/software/zoom/) for details."
comparison:
  row_label: "Alternative"
  columns: ["Best for", "Join without an app", "Recording", "License"]
  rows:
    - feature: "Jitsi Meet"
      values: ["General meetings", "Yes", "With Jibri", "Apache-2.0"]
    - feature: "BigBlueButton"
      values: ["Online classes", "Yes", "Built in", "LGPL-3.0"]
    - feature: "MiroTalk"
      values: ["Self-hosted team meetings", "Yes", "Browser or server-side", "AGPL-3.0"]
    - feature: "Galène"
      values: ["Lectures and webinars", "Yes", "Server-side", "MIT"]
    - feature: "Nextcloud Talk"
      values: ["Meetings within Nextcloud", "Yes", "With recording backend", "AGPL-3.0"]
---

Zoom's free plan limits meeting length, its paid plans are priced per host, and meetings run through Zoom's own infrastructure. Open source video conferencing tools can be self-hosted, let participants join from a browser without an account, and keep meeting data on servers you control.

## How to choose

- **General team and client meetings**: [Jitsi Meet](/software/jitsi/) is the most mature and widely used option.
- **Classes and training**: [BigBlueButton](/software/bigbluebutton/) has whiteboards, polls, and LMS integration.
- **Quick self-hosting with Docker**: [MiroTalk](/software/mirotalk/) is fast to deploy and has a modern interface.
- **Lectures on modest hardware**: [Galène](/software/galene/) is the lightest server here.
- **Already using Nextcloud**: [Nextcloud](/software/nextcloud/) Talk keeps meetings next to your files and calendars.

## What you give up

Self-hosting requires a Linux server and some technical setup, and large meetings need enough bandwidth and CPU. Zoom's webinar platform, phone system, and marketplace apps have no direct open source equivalent.
