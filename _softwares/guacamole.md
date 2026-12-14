---
layout: software
title: "Apache Guacamole"
slug: guacamole
tagline: "Clientless remote desktop gateway for RDP, VNC, and SSH in the browser"
type: open-source
license: Apache-2.0
website: https://guacamole.apache.org
developer: "Apache Software Foundation"
repository: https://github.com/apache/guacamole-server
latest_version: "1.6.0"
version_checked_at: 2026-12-14
platforms: [Linux, Docker, Web]
category: remote-desktop
self_hostable: true
logo: /assets/images/software/guacamole.svg
alternative_to:
  - anydesk
  - teamviewer
description: "Apache Guacamole is a free, Apache-2.0 remote desktop gateway that lets you reach RDP, VNC, and SSH machines from a web browser with no client software."
last_modified_at: 2026-12-14
faq:
  - question: "What does clientless mean in Apache Guacamole?"
    answer: "Users need only a web browser. The Guacamole server connects to the remote machine over RDP, VNC, SSH, or Telnet and streams the session to the browser, so nothing is installed on the user's device."
  - question: "Does Guacamole replace AnyDesk for remote support?"
    answer: "Not directly. Guacamole connects to machines that already run an RDP, VNC, or SSH server and that the gateway can reach on the network. It has no connect-by-ID service for helping someone on an unknown network."
  - question: "How do I install Apache Guacamole?"
    answer: "The usual route is Docker: the guacd daemon, the Guacamole web application, and a database for users and connections. It can also be built from source on Linux."
---

## Overview

Apache Guacamole is an open source remote desktop gateway maintained by the Apache Software Foundation. It sits between users and the machines they need to reach: the server connects to remote computers using standard protocols (RDP, VNC, SSH, Telnet, and Kubernetes), and users open those sessions in an ordinary web browser using HTML5, with no plugin or client app.

A Guacamole deployment has two main parts: guacd, a native daemon that speaks the remote desktop protocols, and a Java web application that serves the browser interface and handles users, permissions, and saved connections. Version 1.6.0, released in June 2025, improved rendering performance and Docker support.

## Is Apache Guacamole Open Source?

Yes. Guacamole is an Apache Software Foundation project released under the Apache-2.0 license. The server and web client are on GitHub as [guacamole-server](https://github.com/apache/guacamole-server) and [guacamole-client](https://github.com/apache/guacamole-client). There is no paid edition from the project, though some companies sell commercial support.

## Key Features

- **Browser-only access**: RDP, VNC, SSH, and Telnet sessions in any modern browser
- **Central connection management**: saved connections, users, and groups in one place
- **Authentication options**: database, LDAP, SAML, OpenID Connect, and two-factor authentication through extensions
- **Session recording**: optional recording of sessions for auditing and playback
- **Clipboard and file transfer**: supported for protocols that allow them
- **Connection sharing**: share an active session with another user for support or training

## Use Cases

- **Remote access to internal servers**: one web entry point to RDP and SSH hosts on a private network
- **Bastion or jump host**: controlled, audited access without handing out VPN access
- **Labs and classrooms**: browser access to lab machines from any device
- **Home lab access**: reaching home machines from any browser through a single gateway

## Who It's For

Apache Guacamole is for administrators who want browser-based access to machines they already manage, through one controlled gateway. It does not replace connect-by-ID tools for ad hoc support of someone else's computer, because the gateway must be able to reach each target machine over the network.
