---
layout: software
title: "SolveSpace"
slug: solvespace
tagline: "Lightweight open source parametric 2D and 3D CAD"
type: open-source
license: GPL-3.0
website: https://solvespace.com
developer: "SolveSpace contributors"
repository: https://github.com/solvespace/solvespace
latest_version: "3.3"
version_checked_at: 2026-12-14
platforms: [Windows, macOS, Linux, Web]
category: cad
logo: /assets/images/software/solvespace.svg
alternative_to:
  - fusion-360
  - autocad
  - solidworks
description: "SolveSpace is a small, free, GPL-3.0 parametric 2D and 3D CAD tool with a constraint-based sketcher, STEP and STL export, and a browser version."
last_modified_at: 2026-12-14
faq:
  - question: "Is SolveSpace good for 3D printing?"
    answer: "Yes. It exports STL and other mesh formats, and its constraint-based sketches make it easy to adjust dimensions of printable parts."
  - question: "Does SolveSpace support fillets and chamfers?"
    answer: "Not as automatic features on 3D solids. Fillets can be drawn as tangent arcs in a sketch before extruding, but there is no one-click edge fillet as in Fusion 360 or FreeCAD."
  - question: "Can I use SolveSpace in a browser?"
    answer: "Yes. A web version runs at solvespace.com, alongside the desktop builds for Windows, macOS, and Linux."
---

## Overview

SolveSpace is an open source parametric CAD program for 2D drawings and 3D parts, originally written by Jonathan Westhues and now developed by a community of contributors. It is built around a geometric constraint solver: you sketch roughly, then add dimensions and relationships such as parallel, tangent, or equal length, and the solver positions the geometry to satisfy them. Changing a dimension later updates every part of the model that depends on it.

The application is unusually small, a single executable of a few megabytes, and starts almost instantly. Models are built from a sequence of groups, such as sketches, extrusions, revolves, lathes, and helices, combined with boolean operations. Version 3.2 (March 2026) and 3.3 (October 2026) improved the NURBS geometry kernel and the solver, and a multi-threaded web version is available on the project site.

## Is SolveSpace Open Source?

Yes. SolveSpace is released under the GPL-3.0, and the source is on [GitHub](https://github.com/solvespace/solvespace). Its constraint solver is also available as a library and is used by other open source CAD projects.

## Key Features

- **Constraint-based sketching**: dimensions and geometric relationships solved automatically
- **Parametric 3D modeling**: extrude, revolve, lathe, and helix operations with boolean union, difference, and intersection
- **Assemblies**: linking parts into assemblies and checking for interference
- **Export**: STEP, STL, and other mesh formats for 3D models; DXF, SVG, and PDF for 2D drawings
- **Mechanism analysis**: exploring how linkages move by dragging constrained geometry
- **Web version**: runs in the browser without installation
- **Small footprint**: a single small executable with fast startup

## Use Cases

- **3D-printed parts**: brackets, enclosures, and functional parts with exact dimensions
- **Laser and CNC cutting**: 2D profiles exported as DXF or SVG
- **Simple mechanisms**: checking linkage movement before building
- **Learning parametric CAD**: a small tool for understanding constraints and design intent

## Who It's For

SolveSpace is for makers and engineers who want a fast, minimal parametric CAD tool for parts of moderate complexity. It lacks automatic fillets and chamfers on solids, drawing sheets with title blocks, and CAM, so larger mechanical projects are usually better served by FreeCAD.
