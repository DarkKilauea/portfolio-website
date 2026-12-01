---
title: "Navigation Links for Godot Engine"
date: 2022-09-01
extra:
  date_display: "2022 - 2023"
  image: "nav_link_editor.jpg"
  image_alt: "NavigationLink3D node in the Godot editor, its start and end points bridging two navigation mesh regions"
  tags: ["C++", "Godot", "Navigation", "Open Source"]
  repo_url: "https://github.com/godotengine/godot/pull/63479"
---

The NavigationLink node lets AI characters follow routes that leave the navigation mesh surface, such as ladders, jump points, teleporters, and crawl spaces. Pathfinding considers these links, while the game decides how to animate the traversal. The node shipped in Godot 4.3 in August 2024.

- Added the 2D and 3D nodes, link support in the navigation server backends, the editor plugins, and the debug visualizations.
- Followed up with gizmo fixes, owner assignment for editor plugins, path query changes, and API consistency work across the navigation classes.
