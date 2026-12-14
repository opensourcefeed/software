---
layout: software
title: "Dune 3D"
slug: dune3d
tagline: "Open source parametric 3D CAD with fillets, chamfers, and STEP support"
type: open-source
license: GPL-3.0
website: https://dune3d.org
developer: "Lukas K."
repository: https://github.com/dune3d/dune3d
latest_version: "1.4.0"
version_checked_at: 2026-12-14
platforms: [Linux, Windows]
category: cad
logo: /assets/images/software/dune3d.svg
alternative_to:
  - fusion-360
  - solidworks
description: "Dune 3D is a free, GPL-3.0 parametric 3D CAD application with constraint-based sketching, fillets and chamfers, and STEP import and export."
last_modified_at: 2026-12-14
faq:
  - question: "Who makes Dune 3D?"
    answer: "Dune 3D is developed by Lukas K., the author of the open source PCB design suite Horizon EDA. It was first released in 2024."
  - question: "Does Dune 3D run on macOS?"
    answer: "Ready-made builds are provided for Windows (an MSI installer) and Linux (through Flathub). On macOS it can be built from source using the project's build instructions."
  - question: "Can Dune 3D open STEP files?"
    answer: "Yes. It imports STEP models, for example to design an enclosure around an existing board or part, and exports STEP for use in other CAD and CAM software."
---

## Overview

Dune 3D is an open source parametric 3D CAD application created by Lukas K., the developer of the Horizon EDA electronics design suite. He started it because existing open source CAD tools did not fit his workflow for designing 3D-printed enclosures for electronics projects: he wanted SolveSpace's sketching workflow combined with STEP import and fillets, and the first release appeared in 2024.

Dune 3D combines the constraint solver from SolveSpace with the OpenCASCADE geometry kernel. The solver handles sketches and constraints, while OpenCASCADE provides solid modeling operations that SolveSpace does not have, such as fillets and chamfers, and reliable STEP import and export. Version 1.4.0, released in January 2026, added DXF export, an improved constraining workflow, and a navigation cube for switching views.

## Is Dune 3D Open Source?

Yes. Dune 3D is released under the GPL-3.0, and the source is on [GitHub](https://github.com/dune3d/dune3d). There is no paid edition.

## Key Features

- **Constraint-based sketching**: sketches on workplanes with dimensions and geometric constraints
- **Solid modeling**: extrusions, lathes, and boolean operations on the OpenCASCADE kernel
- **Fillets and chamfers**: applied directly to edges of solid bodies
- **STEP import and export**: bring in reference models and export finished parts
- **DXF export**: closed paths from a sketch group, for example board outlines for Horizon EDA
- **Navigation cube**: quick switching between standard views
- **Spacebar menu**: every tool and action reachable from a single searchable menu, as in Horizon EDA

## Use Cases

- **Electronics enclosures**: modeling cases around imported STEP models of circuit boards
- **3D-printed parts**: functional parts with fillets and exact dimensions
- **Mechanical brackets and fixtures**: parts that are later exported as STEP for machining

## Who It's For

Dune 3D is for makers and electronics designers who want a modern, focused parametric CAD tool with proper fillets, chamfers, and STEP support. It is a young project focused on individual parts, without technical drawing sheets or CAM, and macOS users need to build it from source.
