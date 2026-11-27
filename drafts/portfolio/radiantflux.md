---
title: "RadiantFlux: Swappable Rendering Back Ends"
date: 2014-05-30
extra:
  date_display: "2014 - 2016"
  tags: ["C#", "Graphics", "Rendering"]
  repo_url: "https://bitbucket.org/dark_kilauea/radiantflux"
---

RadiantFlux is a rendering library where the back end is a choice instead of a dependency. Calling code works against interfaces, and separate assemblies implement them on a GPU or on the CPU.

- Defines `IImageBuffer` and `ICompositor` as the contract every back end meets.
- Implements an OpenGL back end with shader compilation and parameter binding, and reports each failure as its own exception type.
- Implements a software back end with a basic image buffer and compositor for the no-GPU path.
- Includes a WinForms host application that displays the rendered output.
