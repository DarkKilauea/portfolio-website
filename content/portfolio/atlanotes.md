---
title: "Atlanotes: Mapping Places and the Stories About Them"
date: 2026-11-30
extra:
  date_display: "2025 - Present"
  tags: ["Security", "Infrastructure", "AI Agents"]
  live_url: "https://atlanotes.com/"
---

Atlanotes is a geo-social platform for documenting real-world places. A note pins itself to a location and carries a date that can sit years in the past or years in the future, so a closed restaurant and a planned event share one map. People discuss each note, and profile pages show a scrollable history of the places you have marked. I share the code base with the project's lead author.

My work concentrates on infrastructure, security, backend services, and an autonomous agent pipeline:

- Harden the backend against abuse through content authorization, upload validation, rate limiting, and security headers.
- Build the deployment infrastructure, including the CI/CD pipeline and a data layer that runs on more than one database engine.
- Add automated quality checks, from a black-box API test suite to a daily QA pass that explores the running app in a real browser.
- Build an autonomous agent pipeline that finds and fixes small bugs, lint, security, and QA issues on its own, guarded by review gates and watched from an operations dashboard.
- Write the coding and communication rules the repository's AI agents work under, so their changes match the code base's standards.
