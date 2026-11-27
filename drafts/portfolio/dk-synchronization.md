---
title: "DK.Synchronization: Cross-Source Data Sync Protocol"
date: 2016-12-15
extra:
  date_display: "2016 - 2017"
  tags: ["C#", "Data", "Libraries"]
  repo_url: "https://bitbucket.org/dark_kilauea/synchronization"
---

DK.Synchronization defines a protocol for keeping the same data in step across two or more sources. Each source plugs in behind an adaptor, so the sync logic stays the same no matter where the records live.

- Describes changes in a source-neutral protocol that two or more endpoints can replay.
- Ships adaptors for common sources such as SQL databases.
- Marked pre-alpha, and the README states plainly that it is not ready for production use.
