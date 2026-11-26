---
title: "Traceflame: Low-Overhead CLI Profiler"
date: 2024-10-15
extra:
  date_display: "2024"
  tags: ["Linux", "eBPF", "C", "Python"]
  repo_url: "https://github.com/example/traceflame"
---

Traceflame is a command-line interface (CLI) profiler that pinpoints CPU bottlenecks in live Linux services without restarting them.

It samples kernel and user-space call stacks through Linux `perf_event_open` and Extended Berkeley Packet Filter (eBPF) programs. It exports those samples as interactive Scalable Vector Graphics (SVG) flamegraphs or Chrome Trace Event files.
