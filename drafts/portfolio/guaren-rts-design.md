---
title: "Guaren: Real-Time Strategy Design and Engine Start"
date: 2010-01-24
extra:
  date_display: "2010"
  tags: ["Game Design", "C++"]
---

Guaren is a real-time strategy game I designed on paper before writing code. The design documents define the rules, and the engine skeleton splits the program into the parts those rules need.

- Defines factions that each spend a 100 point stat budget, so a new race is data rather than new code.
- Specifies buildings, units, skills, mines, and emergency aid that helps a player recover from a bad engagement.
- Establishes the setting through four faction documents: the Concordance, the Ker'san Alliance, the Coalition, and the Mechanium.
- Starts the engine as three projects: EngineCore, Client, and DedicatedServer.
- Runs alongside a sibling design, Project RPS, which explores a rock-paper-scissors RTS with resource points and user-importable models.
