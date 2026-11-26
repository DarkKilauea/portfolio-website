---
title: "Declarative Homelab and GitOps Cluster"
date: 2023-06-01
extra:
  date_display: "2022 - 2023"
  tags: ["Kubernetes", "Terraform", "WireGuard", "Prometheus"]
  repo_url: "https://github.com/example/homelab"
---

This configuration automates bare-metal server provisioning and application deployment for a self-hosted home lab. Every infrastructure change ships through Git commits rather than manual shell commands.

Terraform provisions the hosts, Kubernetes schedules the workloads, WireGuard connects remote nodes over an encrypted mesh, and Prometheus monitors health metrics.
