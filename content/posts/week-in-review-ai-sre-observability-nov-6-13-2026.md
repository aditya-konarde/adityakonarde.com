---
title: "Week in Review: AI, SRE & Observability — November 6–13, 2026"
date: 2026-11-13
tags: ["ai", "sre", "observability", "weekly-roundup"]
description: "Google opens Gemini 4 Carbon to paying users, Anthropic starts its IPO roadshow, Railway reports a build-sandbox breach affecting about 100,000 workspaces, and NVIDIA's board names an interim CEO."
author: "Aditya Konarde"
showToc: true
TocOpen: true
---

GitHub moved a core Actions database to a new cloud region, and that region's rate limits rejected the traffic. Phala served production inference from a GPU server that wasn't fully hardened. Both times, new capacity went live before it was checked like the old capacity.

## AI & machine learning

**Google makes Gemini 4 Carbon generally available.** On 2026-11-10 Google opened Carbon to developers, enterprises, scientists, and Google AI Ultra subscribers in the Gemini app, Antigravity, and AI Mode in Search, at the same introductory $2/$10 per million input/output tokens as Argon. Two weeks earlier, access had been limited to a set of cybersecurity defenders in the Fairwind Program.
[Source](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/)

**Google releases Gemini 4 Hydrogen.** Announced 2026-11-12, it costs $1.50/$7.50 per million tokens flat across its 1M context and scores 51 on the Artificial Analysis Intelligence Index, one point above Gemini 4 Argon. Google reports Terminal-Bench 4.1 rising from 18.2% on Gemini 3.8 Flash to 57%.
[Source](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)

**Anthropic ships Claude Fable 5.2 and Mythos 5.2.** Released 2026-11-09, they're one model in two configurations: Fable has cyber and biology safeguards and is open to everyone, while Mythos is limited to verified organizations. Both cost $8/$40 per million input/output tokens with a 1M-token context, and Anthropic says output is up to 30% faster than 5.1.
[Source](https://www.anthropic.com/claude-fable-and-mythos-5-2)

**Anthropic launches its IPO roadshow.** On 2026-11-10 Anthropic began the roadshow for a proposed offering of 825 million Class A shares -- 801,351,354 from the company and 23,648,646 from existing stockholders -- at an expected $70 to $78 per share, to list on Nasdaq as ANT.
[Source](https://www.anthropic.com/news/roadshow-launch)

## Site reliability engineering

**A region migration overloaded GitHub Actions.** On 2026-11-09 from 18:07 to 18:59 UTC, traffic shifted to a newly migrated Actions database exceeded the new region's capacity and rate limits, affecting 28% of workflow runs on average and 65% at peak. GitHub will shift traffic in smaller steps for the remaining migrations. Critical incidents followed on [2026-11-10](https://www.githubstatus.com/incidents/hnf21m9jkl3c) and [2026-11-11](https://www.githubstatus.com/incidents/dvy0t3mvh1lg).
[Source](https://www.githubstatus.com/incidents/tp8cghg7tlc4)

**Phala's breach exposed OpenRouter inference requests.** An attacker chained a legacy internet-facing service to management interfaces that trusted loopback callers without authentication, then took over a GPU server lacking full production hardening. If OpenRouter sent your DeepSeek V4 Flash 0731 requests to Phala between 2026-10-21 and 2026-11-08, rotate any secrets in them.
[Source](https://phala.com/posts/phala-november-preliminary-incident-report)

**Railway published its October breach postmortem.** The 2026-11-10 report says an attacker escaped filesystem isolation on a multi-tenant build VM starting 2026-10-20 and later decrypted customer variables for at most 1.85% of workspaces, about 100,000. Railway evicted the attacker at 09:24 UTC on 2026-10-21, halted builds twice, and invalidated every user session and token.
[Source](https://blog.railway.com/p/incident-report-october-security-incident)

**Jensen Huang resigns as NVIDIA CEO.** On 2026-11-12 NVIDIA said Huang resigned as president, CEO, and a board member, effective immediately, and appointed CFO Colette Kress as interim CEO. On 2026-11-23 the board unanimously [reinstated Huang](https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director) as president, CEO, and a director.
[Source](https://nvidianews.nvidia.com/news/nvidia-announces-ceo-transition)

## Observability

**The OpenTelemetry Collector deprecates the `batch` processor.** Exporter-level batching in `sending_queue` becomes the default in v0.171.0 (planned February 2027), and `batch` is removed in v0.177.0 (May 2027). The new default won't remove `batch` from your pipelines, so do it yourself or switch to the `queue_batch` replacement.
[Source](https://opentelemetry.io/blog/2026/collector-batching-migration/)

**ClickHouse Observability enters public beta.** Announced 2026-11-09, it's a managed OTLP endpoint on ClickHouse Cloud with the ClickStack UI and an MCP server for agents. Logs and traces cost $0.20 per GB and metrics $0.10 per million data points (half during the beta); per-point billing means extra labels add no cardinality charge.
[Source](https://clickhouse.com/blog/announcing-clickhouse-observability)

## Quick links

- Alertmanager [0.35.0](https://github.com/prometheus/alertmanager/releases/tag/v0.35.0) replaces `--enable-feature=auto-gomemlimit` with `--auto-gomemlimit` and rejects unnamed eventrecorder outputs.
- NVIDIA's [NVKE and NVKR](https://developer.nvidia.com/blog/manage-kubernetes-clusters-for-gpu-infrastructure-with-nvidia-kubernetes-engine/) run managed Kubernetes on GPU clusters; both are public preview.
- NVIDIA's OpenShell, an agent governance runtime, [joined the CNCF Sandbox](https://www.cncf.io/blog/2026/11/10/welcoming-openshell-to-the-cncf-open-governance-to-secure-agentic-ai/) at KubeCon + CloudNativeCon North America on 2026-11-10.
- EKS Provisioned Control Plane 4XL and 8XL tiers now get a [24 GB etcd database](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-eks-provisioned-control-plane-larger-etcd-database/), up from 16 GB.
- Meta's [Muse Ember](https://research.meta.ai/blog/muse-ember) is its smallest model, built for tool calls and extraction.

## My take

GitHub's fix is cheap to copy: put the target region's rate limits and quotas on the cutover checklist, and move traffic in steps you can roll back. A migration isn't done when the data lands.

See you next Friday.
