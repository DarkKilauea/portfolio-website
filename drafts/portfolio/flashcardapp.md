---
title: "FlashCardApp: Language Practice with Pronunciation Scoring"
date: 2024-08-31
extra:
  date_display: "2024"
  tags: [".NET", "MAUI", "C#"]
  repo_url: "https://github.com/DarkKilauea/FlashCardApp"
---

FlashCardApp practices foreign language phrases on phones and desktop from one code base. Each card holds the phrase, a pronunciation hint for English speakers, and the English meaning.

- Scores your spoken attempt from 0 to 1 by sending the expected text to a pronunciation assessment service and comparing it to what it heard.
- Speaks each phrase back through text to speech.
- Organizes the app as Models, ViewModels, Views, Services, and per-platform folders under .NET MAUI.
