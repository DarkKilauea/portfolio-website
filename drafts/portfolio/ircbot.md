---
title: "IRCBot: Configurable IRC Bot"
date: 2016-06-09
extra:
  date_display: "2016"
  tags: ["C#", ".NET", "Chat"]
  repo_url: "https://bitbucket.org/dark_kilauea/ircbot"
---

IRCBot connects to an IRC server and runs as a configurable bot rather than a fixed script. Server, identity, and bot behavior each come from a configuration file.

- Verifies the whole configuration before it attempts a connection, so a bad server or identity fails immediately instead of half-connecting.
- Supports SSL connections to the server.
- Separates the bot logic from the console host so the same bot runs unattended.
