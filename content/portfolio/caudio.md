---
title: "cAudio: 3D Audio Engine for Games"
date: 2008-06-01
extra:
  date_display: "2008 - 2011"
  tags: ["C++", "OpenAL", "Audio", "Open Source"]
  repo_url: "https://github.com/r4stl1n/cAudio"
---

cAudio lets a game play 3D audio without writing raw OpenAL code. I co-authored the library with Raynaldo Rivera and Murat Sari, and the copyright header of every public header names all three of us.

- Supports every OpenAL Effects Extension effect and filter, so a designer can attach EAX reverb, distortion, or a flanger to any number of sources.
- Adds a capture API that streams a microphone or line input into the application.
- Loads, plays, and captures audio on separate threads, and the API is thread safe.
- Ships a plugin system that accepts dynamic or statically linked plugins, with official MP3 decoder and EAX legacy preset plugins.
- Replaces the default allocator with an overridable memory system and a memory tracker that reports leaks and usage statistics.
- Shipped SDKs for Windows, Linux, Mac OS X, and iPhone, plus a C# wrapper.

The library uses the zlib license and still ships through vcpkg and xmake today.
