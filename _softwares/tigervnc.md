---
layout: software
title: "TigerVNC"
slug: tigervnc
tagline: "High-performance open source VNC server and viewer"
type: open-source
license: GPL-2.0
website: https://tigervnc.org
developer: "TigerVNC Project"
repository: https://github.com/TigerVNC/tigervnc
latest_version: "1.16.2"
version_checked_at: 2026-12-14
platforms: [Linux, Windows, macOS]
category: remote-desktop
logo: /assets/images/software/tigervnc.svg
alternative_to:
  - anydesk
description: "TigerVNC is a free, GPL-2.0 VNC server and viewer focused on performance, used to run and access remote Linux desktops over the network."
last_modified_at: 2026-12-14
faq:
  - question: "Does TigerVNC have a server for Windows?"
    answer: "The TigerVNC viewer runs on Windows, macOS, and Linux, but the server is aimed at Linux and other Unix-like systems. Windows machines usually use their built-in RDP server or a different VNC server."
  - question: "Is TigerVNC encrypted?"
    answer: "TigerVNC supports TLS encryption through its VeNCrypt security types. Many users also tunnel VNC over SSH for an extra layer of protection."
  - question: "Can TigerVNC connect through firewalls like AnyDesk?"
    answer: "No. The viewer connects directly to the server's address and port, so you need network access to the machine, for example through a VPN or SSH tunnel."
---

## Overview

TigerVNC is an open source implementation of VNC (Virtual Network Computing), the protocol for viewing and controlling a remote desktop. It began in 2009 as a fork of TightVNC, with contributions from Red Hat and others, and focuses on speed and correctness, which makes it usable for 3D and video applications over a fast network.

The project provides a cross-platform viewer for Windows, macOS, and Linux, and servers for Linux and other Unix-like systems. Its Xvnc server can run independent virtual desktops for multiple users on one machine, and its x0vncserver shares an existing physical desktop. TigerVNC is packaged by most major Linux distributions and is a common choice for remote Linux workstations.

## Is TigerVNC Open Source?

Yes. TigerVNC is released under the GPL-2.0, and the source is on [GitHub](https://github.com/TigerVNC/tigervnc). There is no paid edition or hosted service.

## Key Features

- **Fast VNC viewer**: optimized encodings for responsive remote desktops on Windows, macOS, and Linux
- **Virtual desktops**: Xvnc runs separate desktop sessions per user on a Linux server
- **Share an existing desktop**: x0vncserver exposes the physical display
- **TLS encryption**: VeNCrypt security types for encrypted sessions
- **Standard VNC compatibility**: works with other VNC servers and viewers
- **systemd integration**: per-user VNC sessions managed as system services

## Use Cases

- **Remote Linux workstations**: full desktop sessions on servers or lab machines
- **Multi-user Linux servers**: several people working in their own virtual desktops
- **Headless machines**: graphical access to systems without a monitor

## Who It's For

TigerVNC is for users and administrators who need fast, standard remote desktop access to Linux machines on a network they control. It has no connect-by-ID or relay service, so reaching machines across the internet requires a VPN, SSH tunnel, or port forwarding.
