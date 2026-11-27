---
title: "OpenCL Raytracing Video Driver for Irrlicht"
date: 2012-07-07
extra:
  date_display: "2012"
  tags: ["C++", "OpenCL", "Graphics", "Game Development"]
---

This driver lets an Irrlicht application render its scene by ray tracing instead of rasterizing. The application keeps using the normal Irrlicht API, and the driver does the pixel work on the GPU through OpenCL.

- Implemented `CRaytracerVideoDriver` as a subclass of `CNullDriver`, so the driver satisfies the engine's `IVideoDriver` contract without inheriting any rasterization code.
- Added `CRaytracerTexture` so ray traced results feed the engine's normal texture pipeline.
- Gated the whole feature behind the `_IRR_COMPILE_WITH_RAYTRACER_` define, and `IrrCompileConfig.h` documents it as Dark_Kilauea's raytracing video driver.
- Built against the Irrlicht trunk checkout so the driver tracked upstream changes during development.
