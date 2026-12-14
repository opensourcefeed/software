---
layout: software
title: "QCAD"
slug: qcad
tagline: "Open source 2D CAD for technical drawings, plans, and schematics"
type: open-source
license: GPL-3.0
license_note: "The Community Edition is GPL-3.0. QCAD Professional adds proprietary, paid plugins, including DWG support."
website: https://qcad.org
developer: "RibbonSoft"
repository: https://github.com/qcad/qcad
platforms: [Windows, macOS, Linux]
category: cad
logo: /assets/images/software/qcad.svg
alternative_to:
  - autocad
description: "QCAD is a free, GPL-3.0 2D CAD application for technical drawings, building plans, and schematics, with native DXF support and AutoCAD-like tools."
last_modified_at: 2026-12-14
faq:
  - question: "Can QCAD open DWG files?"
    answer: "The free Community Edition works natively with DXF. DWG import and export come with QCAD Professional, which adds proprietary plugins and is sold for a one-time fee."
  - question: "What is the difference between QCAD and LibreCAD?"
    answer: "LibreCAD was forked from an older version of QCAD (2.x) in 2010. QCAD 3 is a later rewrite by RibbonSoft with a scripting interface and a broader set of drafting tools."
  - question: "Does QCAD do 3D modeling?"
    answer: "No. QCAD is a 2D CAD application. For parametric 3D modeling, use a tool such as FreeCAD."
---

## Overview

QCAD is an open source 2D CAD application for technical drawings such as building plans, interiors, mechanical parts, and schematics. It is developed by RibbonSoft, a Swiss company, and has been around since 1999; the current QCAD 3 series is a rewrite with a modern interface and an ECMAScript (JavaScript) interface for extending the application.

The free Community Edition is the full drafting application from the public source repository. RibbonSoft funds development by selling QCAD Professional, which combines the Community Edition with proprietary plugins for DWG support, PDF import, and additional tools. QCAD uses DXF as its native format, which keeps drawings compatible with AutoCAD and other CAD software.

## Is QCAD Open Source?

Yes. The QCAD Community Edition is released under the GPL-3.0, and the source is on [GitHub](https://github.com/qcad/qcad). QCAD Professional is a paid product that adds proprietary plugins on top of that open source core.

## Key Features

- **2D drafting tools**: lines, arcs, polylines, splines, hatches, and dimensions
- **Layers and blocks**: layer management and reusable blocks, including nested blocks
- **Native DXF**: drawings saved in DXF for exchange with AutoCAD and other tools
- **Part library**: a library of ready-made parts and symbols
- **Snap and constraint tools**: object snaps and construction aids for precise drawing
- **Printing and plotting**: print to scale, with multiple pages
- **Scripting**: extend or automate QCAD with ECMAScript (JavaScript)

## Use Cases

- **Architectural plans**: floor plans and building layouts
- **Mechanical drawings**: 2D part drawings with dimensions
- **Schematics and diagrams**: electrical and technical schematics
- **Laser cutting and CNC**: 2D profiles saved as DXF

## Who It's For

QCAD is for people who need precise 2D drafting and are comfortable with an AutoCAD-style workflow. Users who exchange DWG files regularly will need the paid Professional edition or a separate converter, and anyone who needs 3D modeling should pair it with a 3D CAD tool.
