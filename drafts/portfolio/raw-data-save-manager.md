---
title: "RawDataSaveManager: Game Save File Management"
date: 2017-05-13
extra:
  date_display: "2017"
  tags: ["C#", "WPF", "Libraries"]
  repo_url: "https://bitbucket.org/dark_kilauea/rawdatasavemanager"
---

RawDataSaveManager gives a game one place to own its save files. Callers work with named profiles and slots instead of paths on disk.

- Models one save slot as `SaveProfile` and coordinates create, rename, and delete operations in `GameSaveManager`.
- Persists application settings in `ConfigurationStore` and per-player data in `ProfileStore`.
- Ships a WPF front end with dialogs for creating and renaming a save.
