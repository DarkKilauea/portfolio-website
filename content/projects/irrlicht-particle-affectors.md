---
title: "Particle Affectors for Irrlicht"
date: 2008-06-09
extra:
  date_display: "2008"
  video: "-brLc8uUeQk"
  image_alt: "Demo video showing the Irrlicht particle affectors in action"
  tags: ["C++", "Graphics", "Game Development"]
  repo_url: "https://github.com/DarkKilauea/IrrlichtParticleAffectors"
  live_url: "https://youtu.be/-brLc8uUeQk"
---

This project added five particle affectors to the Irrlicht Graphics Engine as a source patch against version 1.4.1.

- Collision Response made particles bounce off scene geometry.
- Color Morph faded particle colors over time.
- Random Direction perturbed particle paths.
- Scale resized particles over their lifetime.
- Spline pushed particles along a defined path.

The Scale affector needed changes to the particle system itself. The patch gave every particle its own size and a small user variable, and existing code kept working unchanged. The [announcement post](https://irrlicht.sourceforge.io/forum/viewtopic.php?t=28767) on the Irrlicht forum documents each affector in detail.

The [demo video](https://youtu.be/-brLc8uUeQk) shows each affector in action.
