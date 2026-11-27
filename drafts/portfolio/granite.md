---
title: "Granite Application Framework"
date: 2012-05-12
extra:
  date_display: "2012"
  tags: ["C++", "Libraries"]
---

Granite is a foundation layer for my own C++ projects. It provides the pieces every program needs before it can do useful work, so each new project starts from tested code instead of a blank file.

- Defines platform type aliases such as `uint32_t` in `ctypes.h` so one code base compiles on several compilers.
- Provides `granite::Int<N>`, an arbitrary width integer stored as N bytes, with constructors for every built-in integer type and value semantics.
- Ships a Google Test suite that exercises the integer type.
- Lived on my own Subversion server at `svn.darkkilauea.net`.
