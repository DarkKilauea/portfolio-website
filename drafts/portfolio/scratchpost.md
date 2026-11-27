---
title: "Scratchpost: Component-Based Game Engine"
date: 2011-03-05
extra:
  date_display: "2011"
  tags: ["C++", "Game Development", "Networking"]
---

Scratchpost is a game engine built from components instead of one monolithic runtime. Each component owns one job, and a build selects the components it needs.

- Splits the engine into a renderer component and a scene graph component.
- Ships three targets from the same components: a Windows client, a Linux client, and a Windows dedicated server.
- Lived on my own Subversion server at `darkkilauea.dyndns.org`.
