---
title: "RasterizerDemo: Software Rasterizer"
date: 2017-07-08
extra:
  date_display: "2017"
  tags: ["C++", "Graphics"]
  repo_url: "https://github.com/DarkKilauea/RasterizerDemo"
---

RasterizerDemo draws 3D geometry with code I wrote instead of a graphics API. A renderer class owns the framebuffer and the draw path, and the program opens a window and drives it frame by frame.

- Builds with CMake on Windows and Linux.
- Keeps the whole pipeline in one renderer class so each stage stays easy to inspect.
