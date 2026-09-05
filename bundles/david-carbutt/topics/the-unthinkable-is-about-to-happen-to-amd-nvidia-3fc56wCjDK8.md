---
type: Topic
title: The UNTHINKABLE is About to Happen to AMD & NVIDIA
description: "Cheap open-weight Chinese models are catching frontier ones in under 5 months
  instead of destroying chip demand as January's DeepSeek panic assumed — David Carbutt applies
  Jevons paradox to explain why, lays out AMD's revised trillion-dollar TAM case, and weighs
  four reasons the bet could still fail."
tags:
- nvidia
- amd
- china
- open-source-ai
- semiconductors
- ai-infrastructure
status: stable
published_at: '2026-09-01T19:26:08+00:00'
verified:
  by: llm-wiki-skill/claude
  at: '2026-09-05T22:15:00Z'
generated:
  by: llm-wiki/0.1.0
  at: '2026-09-05T03:33:24Z'
sources:
- id: the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8
  resource: https://www.youtube.com/watch?v=3fc56wCjDK8
  title: The UNTHINKABLE is About to Happen to AMD & NVIDIA
---

# Overview

David Carbutt revisits January's DeepSeek panic — Nvidia's single-day $589B
market-cap loss (17% down, the largest one-day loss any company has
recorded, more than double Nvidia's own prior record set four months
earlier) on fears that a free model matching paid ones made chip spending
wasted — and argues the market had it backwards. SemiAnalysis's own
benchmarking (not labs' self-reported scores) shows open models catching
frontier ones progressively faster each generation: Llama 2 70B took ~14
months to catch GPT-3.5 Turbo, DeepSeek R1 closed the gap in 8.5 months,
and Kimi K2.6 passed Opus 4.5 in 4.5 months — roughly halving each era —
though open models have never actually taken the lead; frontier labs still
produce the step changes.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]
The difference now, per SemiAnalysis, is that current-generation open-weight
models (GLM 5.3, Kimi K3) do real paid work — coding and agentic tasks, the
same work driving Anthropic past $65B in annual recurring revenue — rather
than just winning benchmarks the way DeepSeek R1 did.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]

Carbutt explains the demand response via Jevons paradox: William Jevons
observed in 1865 that more fuel-efficient steam engines increased total
coal consumption rather than reducing it, because cheaper operation made
economical sense in places it never had before. Applied to AI, cheaper
open-weight inference unlocks previously uneconomical jobs — low-margin
customer service, routine small-business paperwork, always-on background
agents, on-device models with no data-center connection — so total compute
consumption rises even as per-unit cost falls; Fireworks, one inference
provider serving mostly open models, now processes ~40 trillion tokens a
day, roughly double OpenAI's own volume as of
March.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8] AMD has
already revised its own forecasts on this basis — raising its server-chip
market growth assumption from 18% to 35% annually and its 2030 TAM estimate
by $60B in seven months, the same stretch open models were supposedly
undercutting demand — while Nvidia points to Jensen Huang's framing that
CPUs and accelerators are additive (more agentic orchestration drives both)
and to 106% quarterly revenue growth with almost no contribution from a
China market currently closed to it.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]

# Key points

- DeepSeek panic (Jan, last year): Nvidia fell 17% in a session, -$589B
  market cap — the largest one-day loss on record for any company, more
  than double Nvidia's own record set four months prior; the whole chip
  index had its worst day since March 2020.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]
- SemiAnalysis's own benchmarking shows open-vs-frontier catch-up time
  roughly halving each generation: Llama 2 70B (~14 months), DeepSeek R1
  (8.5 months), Kimi K2.6 (4.5 months); Epoch AI puts the average lag at
  ~3 months. Open models have never taken the lead outright.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]
- Current open-weight models (GLM 5.3, Moonshot's open-weight Kimi K3,
  shipped July) now do real paid work — coding and agentic tasks — unlike
  DeepSeek R1, which SemiAnalysis says changed almost nothing
  commercially.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]
- Jevons paradox (1865, coal/steam engines): cheaper operation increases
  total consumption by unlocking previously uneconomical uses — applied to
  AI, cheaper open-weight inference makes low-margin customer service,
  routine paperwork, always-on background agents, and on-device models
  newly viable.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]
- Fireworks (one inference provider, mostly open models) processes ~40T
  tokens/day — roughly double OpenAI's own volume as of
  March.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]
- AMD raised its server-chip market growth assumption from 18% to 35%
  annually and its 2030 TAM by $60B in seven months (to $120B+); Lisa Su
  targets data-center chip TAM near $1T by 2030 and AMD EPS of $20 (from
  ~$2.68 in 2025), a target Carbutt calls unusually bold for a historically
  conservative forecaster.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]
- AMD's bet requires the processor-to-accelerator ratio to compress from
  ~1:8 toward ~1:1 (agentic orchestration needs more CPUs) and requires
  taking real share from Nvidia's ~80% market position within 3-5
  years.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]
- Nvidia's Jensen Huang frames CPUs and accelerators as additive, not
  competing; Nvidia's new rack design opens a new ~$200B processor market
  (~$20B revenue already this year); quarterly revenue grew 106% YoY with
  almost none from a China market currently closed to Nvidia — demand
  elsewhere alone absorbed all available supply.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]
- Reduced Chinese chip/memory buying frees up scarce advanced memory
  (all three major producers sold out) for other buyers — even as Chinese
  labs (DeepSeek, Kimi/Moonshot, GLM/Z.AI) drive much of the open-weight
  catch-up race despite export controls.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]
- Jensen Huang: global data-center spend could reach $3-4T by 2030 (from
  ~$800B now); Bank of America raised its AI data-center systems estimate
  from $1.4T to $1.7T by 2030, a 21% revision in one
  update.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]
- Four bear-case risks Carbutt flags: (1) Jevons paradox only holds if
  demand is elastic — an unknown demand ceiling could exist; (2) more total
  demand at lower margins could still be a worse outcome for Nvidia, whose
  premium margins depend on limited customer alternatives; (3) the biggest
  TAM forecasts (Nvidia's, AMD's, BofA's revision) all come from parties
  with a stake in the story; (4) AMD's case specifically needs both
  Nvidia's ~20-year CUDA software moat to weaken and the processor ratio to
  compress as expected — and the broader buildout (chips, memory, data
  centers, power) is ordered years ahead on the assumption usage keeps
  compounding, leaving excess capacity exposed if adoption
  flattens.[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]

# Takeaways

Carbutt's core argument is that January's DeepSeek panic mispriced the
relationship between model cost and chip demand: cheaper open-weight models
don't shrink the chip market via Jevons paradox, they grow it by making
previously uneconomical AI use cases viable, and both Nvidia and AMD are
already revising their forecasts upward on that basis. He frames AMD's Lisa
Su as betting that "nobody has to win the model race for her to win" —
total compute demand rising regardless of which model wins — while
disclosing he personally owns both AMD and Nvidia shares. His two
watch-signals for whether the thesis is wrong: token-volume growth (tests
whether the January panic's premise was right after all) and actual chip
pricing (where rising demand could still coincide with falling
margins).[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]

[^the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8]: "The UNTHINKABLE is About to Happen to AMD & NVIDIA", David Carbutt, YouTube, 2026-09-01 [Mirrored transcript](/references/the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8.md)

# Related topics

- [NVIDIA & AMD CEO: AI Demand to Skyrocket 100X](/topics/nvidia-amd-ceo-ai-demand-to-skyrocket-100x-MPICuV7uSNs.md) — same-series continuation — the AMD/Nvidia demand thesis this episode reapplies Jevons paradox to
- [NVIDIA Just Made Its Biggest Purchase Ever](../../limitless/topics/nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA.md) — shared theme, cross-bundle — Chinese open-source silicon (GLM on Huawei chips there, Jevons-paradox chip-demand growth here) as the same China-catch-up story from two angles
