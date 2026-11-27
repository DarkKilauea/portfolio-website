---
title: "Project Aengima: Half-Life 2 Mod"
date: 2007-10-01
extra:
  date_display: "2007 - 2008"
  tags: ["C++", "Source Engine", "Game Development"]
---

Project Aengima is a Half-Life 2 mod built on the Source SDK. I wrote the logic entities that mappers place in Hammer to drive encounters and puzzles.

- Added `CPAELogicRandomNumber`, an entity that outputs a random value between two bounds so a map can vary an encounter without a scripted sequence.
- Kept the full mod pipeline in one tree: map source, material source, and model source folders plus batch scripts that run Hammer, HLMV, and studiomdl.
- Built against the Episode 2 game code, so every entity compiles into the mod's server DLL.
