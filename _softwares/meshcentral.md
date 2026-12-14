---
layout: software
title: "MeshCentral"
slug: meshcentral
tagline: "Self-hosted, web-based remote management for many computers"
type: open-source
license: Apache-2.0
website: https://meshcentral.com
developer: "Ylian Saint-Hilaire and contributors"
repository: https://github.com/Ylianst/MeshCentral
latest_version: "1.3.2"
version_checked_at: 2026-12-14
platforms: [Windows, macOS, Linux, Web]
category: remote-desktop
self_hostable: true
logo: /assets/images/software/meshcentral.svg
alternative_to:
  - anydesk
  - teamviewer
description: "MeshCentral is a free, Apache-2.0, self-hosted web server for remote desktop, terminal, and file access to many computers through lightweight agents."
last_modified_at: 2026-12-14
faq:
  - question: "Is MeshCentral free?"
    answer: "Yes. MeshCentral is free and open source under the Apache-2.0 license. You run the server yourself; there is no paid edition."
  - question: "Does MeshCentral need software on the remote computer?"
    answer: "Usually yes. Each managed computer runs the small MeshAgent, which connects out to your server. On PCs with Intel AMT, MeshCentral can also connect through the hardware, even when the operating system is not running."
  - question: "How do I install MeshCentral?"
    answer: "The server is a Node.js application installed with npm (npm install meshcentral) or run from a Docker image, on Linux, Windows, or macOS."
---

## Overview

MeshCentral is an open source, web-based platform for managing and remotely controlling computers. It was created by Ylian Saint-Hilaire, originally as an Intel project, and continues to be developed in the open with frequent releases. You run the MeshCentral server on your own machine or VPS, install a small agent on each computer you want to manage, and then reach every device from a web browser.

Because the agents connect outward to your server, managed computers can sit behind firewalls and NAT without port forwarding, which gives MeshCentral the same "reach any machine" quality as hosted remote support tools. Beyond remote desktop, it includes a terminal, file manager, and device inventory, which makes it popular with IT teams and managed service providers that look after many machines.

## Is MeshCentral Open Source?

Yes. MeshCentral is released under the Apache-2.0 license, and the source is on [GitHub](https://github.com/Ylianst/MeshCentral). There is no hosted service or paid tier from the project; you operate the server yourself.

## Key Features

- **Browser-based remote desktop**: control Windows, Linux, and macOS machines from a web page
- **Remote terminal and file manager**: shell access and file transfers without a separate tool
- **Agents behind NAT**: agents connect out to the server, so remote networks need no inbound ports
- **Device groups and user permissions**: organize machines and control who can access them
- **Hardware and software inventory**: details on each managed device
- **Intel AMT support**: out-of-band access on supported Intel PCs, including when the OS is down
- **Two-factor authentication**: optional 2FA for server accounts

## Use Cases

- **IT support for an organization**: one self-hosted console for all company computers
- **Managed service providers**: supporting many client sites from a single server
- **Home lab and family support**: reaching your own and relatives' machines without a third-party service

## Who It's For

MeshCentral is for administrators who look after many computers and want a self-hosted console instead of a per-seat remote support service. It takes more setup than a connect-by-ID tool such as RustDesk, since you need to run and secure a server and deploy agents, but it gives you full control over every connection.
