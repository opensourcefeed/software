---
layout: software
title: "OpenSCAD"
slug: openscad
tagline: "Script-based open source 3D CAD for programmers"
type: open-source
license: GPL-2.0
license_note: "GPL-2.0 with an added exception that permits linking with the CGAL geometry library."
website: https://openscad.org
developer: "OpenSCAD contributors"
repository: https://github.com/openscad/openscad
platforms: [Windows, macOS, Linux]
category: cad
logo: /assets/images/software/openscad.svg
alternative_to:
  - fusion-360
  - solidworks
description: "OpenSCAD is a free, open source 3D CAD modeler where you build solid models by writing code, popular for parametric 3D-printing designs."
last_modified_at: 2026-12-14
faq:
  - question: "Is OpenSCAD still maintained?"
    answer: "Yes. The last numbered stable release was 2021.01, but development continues, nightly builds are widely used, and a 2026.11 release candidate was published in November 2026."
  - question: "Is OpenSCAD good for 3D printing?"
    answer: "Yes. It exports STL and 3MF, and because models are code, a single design can expose parameters such as size or wall thickness for others to adjust."
  - question: "Do I need to know programming to use OpenSCAD?"
    answer: "Basic programming concepts help. Models are written in OpenSCAD's own simple language using shapes, transformations, loops, and modules rather than drawn with the mouse."
---

## Overview

OpenSCAD is an open source 3D CAD application in which models are defined by code instead of being drawn interactively. You write a script that combines primitive shapes such as cubes, cylinders, and spheres with transformations and boolean operations (constructive solid geometry), and OpenSCAD renders the result. Changing a variable at the top of a script regenerates the whole model, which makes it naturally parametric.

The project has existed since 2010 and is a long-standing favorite in the 3D-printing community, where many shared designs are published as OpenSCAD files with adjustable parameters. Its last numbered stable release was 2021.01, but development has continued through nightly builds, which added a much faster geometry backend (Manifold), and a 2026.11 release candidate was published in November 2026.

## Is OpenSCAD Open Source?

Yes. OpenSCAD is released under the GPL-2.0, with an exception that allows linking with the CGAL geometry library, and the source is on [GitHub](https://github.com/openscad/openscad). There is no paid edition.

## Key Features

- **Code-defined models**: solids built from scripts, so every model is parametric by default
- **Constructive solid geometry**: union, difference, and intersection of primitives
- **Extrusion from 2D**: linear and rotational extrusion of 2D shapes and imported DXF or SVG outlines
- **Modules and libraries**: reusable parts and community libraries such as BOSL2 for threads, gears, and fasteners
- **Customizer**: a generated form for adjusting a script's parameters without editing code
- **Export**: STL, 3MF, OFF, and AMF for 3D models; DXF and SVG for 2D output
- **Version control friendly**: plain-text model files that work well with Git

## Use Cases

- **Parametric 3D-printed parts**: boxes, mounts, and adapters generated from a few measurements
- **Shared configurable designs**: models others can resize through the Customizer
- **Programmatic geometry**: patterns, arrays, and shapes that are easier to describe in code than to draw

## Who It's For

OpenSCAD is for people comfortable with code who want precise, repeatable, parametric models, especially for 3D printing. It has no interactive sketcher, no fillet tool on arbitrary edges, and no STEP export in the main build, so it is a poor fit for designers who prefer to draw with the mouse or need to exchange files with mechanical CAD systems.
