---
title: "A Field Guide to Debugging Intermittent Systems Bugs"
date: 2026-10-12
description: "Practical habits for reproducing and isolating non-deterministic failures in concurrent software."
taxonomies:
  tags: ["debugging", "systems", "concurrency"]
---

Intermittent bugs survive when engineers change too many variables at once while trying to reproduce them. Two habits turn rare concurrency failures into repeatable test cases.

## 1. Control the clock and scheduler from a single seed

Pass wall-clock time and network input/output (I/O) through small interfaces so a test harness can drive execution from one numeric seed. When a failure occurs on seed `0x9f4a2c11`, anyone can replay that exact interleaving locally:

```bash
SEED=0x9f4a2c11 cargo test --test simulation_suite
```

## 2. Record state transitions, not just errors

An error log shows where an invariant failed, but it rarely shows how the state became invalid. Writing compact events to an in-memory ring buffer on every state transition exposes the exact sequence that led to the crash.
