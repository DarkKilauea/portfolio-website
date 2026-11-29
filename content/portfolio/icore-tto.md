---
title: "ICore Engine and Server Cluster for TTO"
date: 2008-10-01
extra:
  date_display: "2008 - 2010"
  tags: ["C++", "Game Development", "Networking", "Graphics"]
---

ICore is the engine and server cluster behind TTO, an online game project. The design splits the world across separate programs that talk to each other over a defined message protocol, so one process never has to own the whole game.

- Ships six programs: GameClient, Editor, DataServer, LoginServer, RegionServer, and WorldServer.
- Defines the packet formats between them in a shared MessageProtocols module.
- Renders through Horde3D and keeps renderer, physics, audio, entity, GUI, networking, AI, and editor modules separate inside the client.
- Carries written specifications for a virtual file system and a generic lit shader.
- Keeps research notes on deferred rendering and real-time grass rendering alongside the code.
