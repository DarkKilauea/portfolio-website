---
title: "RegSimulator: Convention Registration Queue Model"
date: 2018-12-25
extra:
  date_display: "2018 - 2019"
  tags: ["C#", "Blazor", "Simulation"]
---

RegSimulator predicted how a registration queue would behave before the line formed on the convention floor. It modeled attendees arriving over time and moving through a route of stages, so staff could see where a process backed up.

- Simulated a configurable number of attendees against a route tree of stages, with queuing behavior at each stage.
- Reported when every attendee had finished and how long the process took.
- Shared one core library between a console front end and a Blazor web front end.
