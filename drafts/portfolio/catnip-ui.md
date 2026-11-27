---
title: "Catnip: Retained UI Layer for Games"
date: 2010-09-19
extra:
  date_display: "2010 - 2011"
  tags: ["C++", "UI", "Game Development"]
---

Catnip is a UI layer that keeps drawing separate from widgets. A widget tree describes what is on screen, and a renderer decides how it gets painted, so the same interface can target a different backend without touching widget code.

- Defines an `IRenderer` interface that owns all painting for the GUI.
- Provides the widget and layout primitives: `UIView`, `UIObject`, `UIFont`, `UIEvent`, `UIPoint`, `UIRect`, and `UISize`.
- Builds as a static library with a companion test project.
