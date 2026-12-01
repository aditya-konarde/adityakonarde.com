---
title: "Week in Review: AI, SRE & Observability — October 23–30, 2026"
date: 2026-10-30
tags: ["ai", "sre", "observability", "weekly-roundup"]
description: "Google's Gemini 4 Carbon leads the AA Intelligence Index at 59, OpenAI prices GPT-6.1 Terra at $1/$5, Anthropic files to list on Nasdaq as ANT, and Cloudflare and GitHub publish handoff postmortems."
author: "Aditya Konarde"
showToc: true
TocOpen: true
---

Two postmortems this week trace back to a handoff that went ahead when it shouldn't have. Cloudflare's inference engine passed a rejected request to decode, and GitHub moved reads to a MySQL cluster that was behind on replication.

## AI & machine learning

**Google releases Gemini 4 Carbon.** Announced 2026-10-28, it ranks #1 on Artificial Analysis Intelligence Index v5.0 with a score of 59 and scores 88.2% on SEC-bench Pro. Access starts with a subset of cyber defenders through Google's Fairwind Program, at an introductory $2/$10 per million input/output tokens.
[Source](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/)

**OpenAI releases GPT-6.1 Terra at $1/$5 per million tokens.** Released 2026-10-26 as `gpt-6.1-terra`, it costs half of GPT-6.1 Sol's API price. OpenAI reports 50.3% on Terminal-Bench 4.0 at max reasoning, up from 21.5% for GPT-5.6 Terra, but says Sol and GPT-6 Astra still win on the hardest coding work.
[Source](https://openai.com/index/introducing-gpt-6-1-terra/)

**Mistral releases Large 4 (Le Chonk) weights.** On 2026-10-29 Mistral published the 1T-parameter MoE (49B active) as [FP8 and NVFP4 checkpoints](https://huggingface.co/blog/mistral-large4) for vLLM and SGLang, and reports it leads open-weight models on Cognition's FrontierCode 2.0 at 19.7%. The modified MIT license allows commercial use, except that a model-as-a-service business needs a separate license.
[Source](https://mistral.ai/news/mistral-large-4-oss/)

**GitHub makes Copilot Fusion generally available.** Launched 2026-10-28, Fusion routes and orchestrates models at Standard, High, and Max effort levels; GitHub reports Fusion Max scored 60 on the Artificial Analysis Coding Agent Index, within two points of Claude Code with Opus 5.5 Max, at about half the average API cost per task. The same day, [Copilot access became available with GitHub Enterprise](https://github.blog/changelog/2026-10-28-github-enterprise-now-includes-access-to-github-copilot/) for sales-assisted Enterprise Cloud customers (usage metered from the first request, no included credits), and [Agent Merge](https://github.blog/changelog/2026-10-28-agent-merge-watches-and-fixes-pull-requests-in-the-cloud/) started watching GitHub pull requests to fix failing Actions workflows and merge conflicts.
[Source](https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion)

**Anthropic files an S-1 to list on Nasdaq as ANT.** On 2026-10-26 Anthropic, PBC filed a Form S-1 with the SEC for a proposed IPO of Class A common stock and said it intends to list on the Nasdaq Global Select Market under the symbol ANT. The share count and price range were not set in the initial filing.
[Source](https://www.anthropic.com/news/s1-sec)

## Site reliability engineering

**Cloudflare's GLM-5.3 deployment served other customers' KV cache.** Between 2026-08-27 and 2026-09-09, 155 Workers AI responses contained data from other customers' requests. The prefill KV pool held 681,280 tokens against a 1,048,576-token context, and SGLang handed over-length prompts to decode as one-token placeholders, so decode read stale pages. The fix is a pool of about 2.04M tokens plus an engine patch that retires rejected requests before KV transfer.
[Source](https://blog.cloudflare.com/kv-cache-exposure-remediation/)

**A cleanup job broke GitHub's MySQL migration.** On 2026-10-27 a gh-ost migration of 7 tables overlapped a job deleting about 59 million App installation records, and replication fell up to an hour behind. From 06:55 to 08:01 UTC, git operations with App server-to-server tokens returned 404 for 1.24% of requests on average. GitHub will now block read cutover when replication delay is high.
[Source](https://www.githubstatus.com/incidents/dnslv7xdl4fj)

## Observability

**OTTL reaches v1.** As of Collector Contrib v0.164.0, OTTL's syntax and standard functions stay backward compatible for all of 1.x. New functions start in the experimental `xottl` module behind the `pkg.ottl.functions.enableExperimental` feature gate.
[Source](https://opentelemetry.io/blog/2026/ottl-v1/)

**The File Log receiver now writes protobuf checkpoints.** From v0.164.0, on the maintainers' benchmark, a 1,000-file checkpoint saves in 3.21 ms instead of 15.38 ms and is about 35% smaller, which matters at the default five saves per second. Old JSON checkpoints are read at startup and rewritten, so read offsets survive the upgrade.
[Source](https://opentelemetry.io/blog/2026/filelog-protobuf-checkpoints/)

## Quick links

- Collector [v0.164.0](https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.164.0) adds the `transform` processor and two other Contrib components to the core distribution.
- Kubernetes 1.34 reached end of life on 2026-10-27 ([releases](https://kubernetes.io/releases/)).
- Liquid AI's [LFM3](https://www.liquid.ai/blog/lfm3) text model fits in about 1 GB at 4-bit.
- Cloudflare [rebuilt range-request caching](https://blog.cloudflare.com/origin-range-requests/) in Pingora and cut R2 p99 latency in half.

## My take

Both postmortems describe a gate that checked a status flag instead of the data. SGLang asked whether a request had finished, not whether it was rejected, and GitHub's read cutover didn't wait on replica lag. Gate stage handoffs on what moved: tokens transferred, rows replicated.

See you next Friday.
