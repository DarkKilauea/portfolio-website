---
title: "Atlanotes: Mapping Places and the Stories About Them"
date: 2025-06-02
extra:
  date_display: "2025 - Present"
  tags: [".NET", "React", "Mapbox", "Security"]
  repo_url: "https://github.com/DarkKilauea/MapNotation-Remix"
---

Atlanotes is a geo-social platform for documenting real-world places. A note pins itself to a location and carries a date that can sit years in the past or years in the future, so a closed restaurant and a planned event share one map. People discuss each note, and profile pages show a scrollable history of the places you have marked. The app runs on .NET 10, React Router v7, and Mapbox GL JS as a hybrid SPA/MPA. I share the code base with the project's lead author.

My work concentrates on authorization, abuse resistance, and operations:

- Serve private-note media to its owner only, and delete stored blobs when their note is deleted.
- Reject oversized uploads before they exhaust server memory, and refuse chunked uploads that target another user's media names.
- Stop serving blobs publicly and remove the CORS policy that made that possible.
- Add per-policy rate limiting for auth, write, and upload endpoints, plus CSP and HSTS security headers.
- Run the same code against SQL Server or PostgreSQL behind a `DatabaseProvider` switch, and add a tool to copy data between the two.
- Add a headless black-box API integration test suite and a daily Playwright QA scout that runs only when master changed.
- Rewrite code base comments in plain language, document public APIs, and encode those rules for the repository's AI agents.
