---
title: "StonehengeBot: Pledge Reporting on Discord"
date: 2018-01-08
extra:
  date_display: "2018"
  tags: ["C#", ".NET Core", "Discord"]
  repo_url: "https://github.com/DarkKilauea/StonehengeBot"
---

StonehengeBot answers questions about a pledge drive from Discord, so people see current totals without leaving the chat. It grew out of the same pattern I taught in my "Let's Write a Discord Bot" talk.

- Lists pledges on request through a command module, with pledge data read from a repository behind configurable options.
- Structures the bot as modules so a new command plugs in without touching the host service.
- Targets .NET Core and includes tests for the pledges repository.
