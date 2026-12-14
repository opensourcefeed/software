---
layout: alternative-to
title: "Open Source Alternatives to Google Meet"
seo_title: "Google Meet Alternatives: 5 Free, Open Source Video Apps"
slug: google-meet
proprietary_slug: google-meet
alternatives:
  - slug: jitsi
    best_for: "Quick video calls from a link, hosted or self-hosted"
    gains: "Meetings that start from a link in the browser, with screen sharing, chat, and breakout rooms; the free public instance or your own server, with no Google account."
    trade_offs: "On meet.jit.si the meeting creator must sign in, and recording on a self-hosted server needs the separate Jibri component."
    migration: "Replace Meet links in calendar invites with Jitsi room links; Jitsi has add-ons for Google Calendar and Outlook."
  - slug: bigbluebutton
    best_for: "Online teaching with whiteboards and breakout rooms"
    gains: "Built for classes: a shared whiteboard, polls, shared notes, breakout rooms, and recordings that replay slides and annotations, with LMS integrations such as Moodle."
    trade_offs: "Needs a dedicated server with specific system requirements, and is heavier than a general meeting tool for everyday calls."
    migration: "Connect BigBlueButton to your learning platform and schedule classes there instead of with Meet links."
  - slug: mirotalk
    best_for: "Modern, self-hosted meetings deployed quickly with Docker"
    gains: "Browser meetings with screen sharing, recording, chat, and a whiteboard, packaged as Docker images that are quick to deploy."
    trade_offs: "Maintained mainly by one developer, and closed-source or rebranded use needs a paid commercial license."
    migration: "Deploy MiroTalk SFU with Docker Compose and share room links in place of Meet links."
  - slug: galene
    best_for: "Lightweight lecture and meeting server on modest hardware"
    gains: "A single, low-resource Go server with no database, proven for university lectures and conferences."
    trade_offs: "A plain interface with fewer features than Meet, and no end-to-end encryption."
    migration: "Install Galène on a small Linux server, define groups for your meetings or classes, and share the group links."
  - slug: nextcloud
    best_for: "Video calls alongside self-hosted files and calendars"
    gains: "Nextcloud Talk adds video calls, chat, and screen sharing to a Nextcloud server, with meetings scheduled from Nextcloud Calendar, the way Meet ties into Google Workspace."
    trade_offs: "Larger calls need the separate High Performance Backend, and Talk is less polished than a dedicated meeting app."
    migration: "Enable the Talk app on your Nextcloud server and schedule meetings from Nextcloud Calendar instead of Google Calendar."
description: "Free, open source Google Meet alternatives with no Google account: Jitsi Meet, BigBlueButton, MiroTalk, Galène, and Nextcloud Talk, all self-hostable."
verdict: "[Jitsi Meet](/software/jitsi/) is the closest open source alternative to Google Meet: people join from a link with no account, and you can self-host it. For online classes with whiteboards, polls, and breakout rooms, use [BigBlueButton](/software/bigbluebutton/); if you already run Nextcloud, its Talk app adds meetings to your existing server."
last_modified_at: 2026-12-14
comparison:
  columns: ["License", "Best for", "Account to join", "Recording", "Hosting"]
  rows:
    - feature: "Jitsi Meet"
      values: ["Apache-2.0", "General meetings and quick calls", "No", "Self-hosted via Jibri", "Free public instance (meet.jit.si) or self-hosted"]
    - feature: "BigBlueButton"
      values: ["LGPL-3.0", "Online classes and training", "No", "Built in, with slide and whiteboard playback", "Self-hosted on a dedicated server, or managed by third-party hosts"]
    - feature: "MiroTalk"
      values: ["AGPL-3.0", "Self-hosted team meetings", "No", "Browser or server-side", "Self-hosted with Docker or Node.js"]
    - feature: "Galène"
      values: ["MIT", "Lectures and low-resource meetings", "Depends on group settings", "Server-side", "Self-hosted on a small server"]
    - feature: "Nextcloud Talk"
      values: ["AGPL-3.0", "Calls within a Nextcloud workspace", "No for guest links", "Through the recording backend", "Self-hosted on a Nextcloud server"]
faq:
  - question: "Is there a free open source alternative to Google Meet?"
    answer: "Yes. Jitsi Meet is the closest general-purpose replacement: it is free, open source, and runs in the browser. On the free public instance at meet.jit.si, the person starting a meeting signs in with a Google, GitHub, or Facebook account (required since August 2023), while participants join without an account. A self-hosted Jitsi server has no sign-in requirement by default and no participant time limits."
  - question: "Which open source Google Meet alternative is best for teaching?"
    answer: "BigBlueButton. It is designed for online classes, with a shared whiteboard, breakout rooms, polls, shared notes, and recordings that replay slides and annotations, and it is built into Moodle and available for Canvas and other learning platforms."
  - question: "What is a good alternative to Jitsi Meet?"
    answer: "[MiroTalk](/software/mirotalk/) is a similar link-based meeting app that is quick to self-host with Docker, [Galène](/software/galene/) is lighter on server resources, and [BigBlueButton](/software/bigbluebutton/) is better for teaching."
  - question: "Is there a Google Meet alternative that works with my own calendar?"
    answer: "Yes. [Nextcloud](/software/nextcloud/) Talk schedules meetings from Nextcloud Calendar on your own server, and Jitsi Meet has add-ons that insert meeting links into Google Calendar and Outlook events."
  - question: "Can I record meetings with an open source Google Meet alternative?"
    answer: "Yes. BigBlueButton records sessions natively and plays them back with slides, whiteboard annotations, chat, and audio in sync. Self-hosted Jitsi Meet records through its Jibri component, which has to be deployed alongside the Jitsi server."
---

Switching from Google Meet to an open source alternative removes the dependency on a Google account or a Workspace subscription, and self-hosting keeps meeting traffic and recordings on infrastructure you control, which matters for organizations with data-residency requirements. None of these alternatives replicates Meet's Calendar and Gmail scheduling integration or Gemini-generated meeting notes, and running your own server takes ongoing administration, but all of them cover video calls, screen sharing, and recording without per-user fees.

## Which One Should You Pick?

- **Want quick, general-purpose video calls, hosted or self-hosted?** → [Jitsi Meet](/software/jitsi/)
- **Running online classes or training with a whiteboard, polls, and breakout rooms?** → [BigBlueButton](/software/bigbluebutton/)
- **Want a modern meeting app you can deploy with Docker in minutes?** → [MiroTalk](/software/mirotalk/)
- **Hosting lectures or meetings on a small, low-cost server?** → [Galène](/software/galene/)
- **Already running Nextcloud for files and calendars?** → [Nextcloud](/software/nextcloud/) Talk
