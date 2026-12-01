---
title: "ICore Engine and Server Cluster for TTO"
date: 2008-10-01
extra:
  date_display: "2008 - 2010"
  tags: ["C++", "Game Development", "Networking", "Graphics"]
---

ICore was the engine and server cluster for TTO, an ambitious MMORPG project. The goal was a large world that stayed editable while players were inside it. That let the team stage live events and change the world without stopping the game.

- The World Server took player requests and sent each one to the region server that owned that part of the world.
- Region Servers ran the game logic and physics for a cell or a group of cells. The design split the world by geography and assigned regions dynamically to a pool of region servers.
- The Data Server streamed assets to the client on demand. The client kept no full local copy, and new assets could arrive during play.
- The Login Server handled user authentication.
- The Game Client rendered the world through Horde3D, predicted local physics, gathered input, and sent player actions to the servers. It folded server updates into its own local copy of the game state.
- The Editor let the team view the live game state and edit terrain or place objects while players were online.
