---
title: "HDR Output for Godot Engine"
date: 2026-02-12
extra:
  date_display: "2024 - 2026"
  image: "sponza_hdr.jpg"
  image_alt: "Sponza scene rendered with HDR output enabled, the sun and sky glowing far brighter than the surrounding walls"
  tags: ["C++", "Godot", "Rendering", "Open Source"]
  repo_url: "https://github.com/godotengine/godot/pull/94496"
  live_url: "https://godotengine.org/article/hdr-output-arrives-in-godot-4-7/"
---

Godot games can now drive HDR monitors, so bright areas like the sun stay bright instead of clipping to white. I built the Windows support, which shipped in Godot 4.7 in April 2026. The official [HDR output article](https://godotengine.org/article/hdr-output-arrives-in-godot-4-7/) features the implementation and describes the broader effort behind the feature.

The hardest part was the API design. It took nearly two years of iteration to find an abstraction that is as simple as possible yet works out of the box in as many situations as possible. A project enables HDR output with one project setting or one window property. The engine then adjusts luminance per window and switches between HDR and SDR output on its own as OS settings change or windows move between monitors. Games that want more control can opt in to manual luminance output.

Every platform needed the same API, so I worked with the contributors behind the [Apple](https://github.com/godotengine/godot/pull/106814), [Linux/Wayland](https://github.com/godotengine/godot/pull/102987), and [Android](https://github.com/godotengine/godot/pull/101977) PRs to keep the design consistent across systems.

- Implemented output through the Direct3D 12 Extended Dynamic Range (EDR) path, which preserves the SDR range while extending highlights up to the display's peak luminance.
- Added window events that fire when the operating system HDR state or luminance values change, so games can react when a player toggles HDR in Windows settings.
