---
title: "SceneMap: Tile-Based Worlds from Scenes"
date: 2021-01-03
extra:
  date_display: "2021"
  image: "scene_map_editor.png"
  image_alt: "SceneMap editor showing building scenes painted onto a grid in the Godot viewport"
  tags: ["GDScript", "Godot", "Add-on"]
  repo_url: "https://github.com/DarkKilauea/godot-scene-map"
---

SceneMap builds tile-based 3D worlds by painting whole scenes onto a grid instead of placing one mesh at a time. Each cell holds a full scene, so a single painted tile can carry its own logic, collisions, and child nodes.

The add-on mirrors the GridMap workflow. A `SceneMap` node provides the same painting and elevation tools, a `ScenePalette` resource groups the paintable scenes, and editor integration lets you paint directly in the viewport.
