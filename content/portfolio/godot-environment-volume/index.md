---
title: "Environment Volume Add-on for Godot"
date: 2022-04-15
extra:
  date_display: "2022 - 2024"
  image: "environment_volume_editor.png"
  image_alt: "EnvironmentVolume node with its highlighted bounds shown in the Godot editor"
  tags: ["GDScript", "Godot", "Add-on"]
  repo_url: "https://github.com/DarkKilauea/godot-environment-volume"
  live_url: "https://godotengine.org/asset-library/asset/1311"
---

Environment Volume lets a game change its look when the camera moves into a defined region, such as entering a cave or an underwater area. The add-on is published on the official Godot Asset Library.

- An `EnvironmentVolume` node applies its environment preset to any camera inside its bounds.
- The `EnvironmentBlender` singleton blends overlapping volumes and restores each camera's original environment on exit.
- Editor tools visualize and adjust the volume bounds directly in the 3D viewport.
