---
title: "Calfurry Remembrance: Convention Memorial Kiosk"
date: 2026-08-04
extra:
  date_display: "2026"
  tags: ["Android", "Kotlin", "Kiosk"]
  repo_url: "https://github.com/DarkKilauea/CalfurryRememberance"
---

Calfurry Remembrance turns a tablet into a memorial display at a convention. Visitors submit a tribute through a Google Form, staff approve it in a Google Sheet, and the tablet shows the approved slides as a carousel all day.

- Reads the approved rows from the sheet every few minutes, with a five minute default, and adds new slides without a restart.
- Keeps the last good slides on screen when the network fails, so a failed check never blanks the display.
- Falls back to a text-only tribute when an image URL is broken or the Drive file is not shared publicly.
- Persists settings, the sheet URL, and the current slides on the device, so a restart or crash loses nothing.
- Ships staff-facing setup and troubleshooting guides that need only the tablet or the sheet.
- Covers the carousel, sheet fetching, and cache behavior with unit tests and UI tests.
