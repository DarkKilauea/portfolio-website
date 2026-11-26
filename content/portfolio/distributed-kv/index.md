---
title: "RaftKV: Distributed Key-Value Engine"
date: 2026-03-01
extra:
  date_display: "2025 - Present"
  image: "preview.svg"
  image_alt: "Architecture diagram showing leader election and log replication across three nodes"
  tags: ["Rust", "Raft", "gRPC", "Tokio"]
  repo_url: "https://github.com/example/raft-kv"
  live_url: "https://example.com/raft-kv"
---

RaftKV is a fault-tolerant key-value storage engine in Rust that keeps data consistent when servers fail. It implements the Raft consensus algorithm so a cluster continues serving reads and writes as long as a majority of nodes remain online.

- Coordinates leader election, snapshot log compaction, and live cluster membership changes over gRPC (Google Remote Procedure Call).
- Verifies cluster safety with a deterministic simulator that injects network partitions and dropped packets across thousands of test seeds.
