---
title: "RegSimulator: Convention Registration Queue Model"
date: 2018-12-25
extra:
  date_display: "2018 - 2019"
  tags: ["C#", "Blazor", "Simulation"]
  repo_url: "https://bitbucket.org/dark_kilauea/regsimulator"
---

RegSimulator predicts how a registration queue behaves before the line forms on the convention floor. It models attendees arriving over time and moving through a route of stages, so staff can see where a process backs up.

- Simulates a configurable number of attendees against a route tree of stages, with queuing behavior at each stage.
- Reports when every attendee has finished and how long the process took.
- Shares one core library between a console front end and a Blazor web front end.
