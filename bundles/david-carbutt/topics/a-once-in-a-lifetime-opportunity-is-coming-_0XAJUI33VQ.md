---
type: Topic
title: A Once in a Lifetime Opportunity is Coming
description: "Memory chips (DRAM, NAND, HBM) have become AI's binding supply constraint, and David Carbutt argues the physical-infrastructure owners — like SpaceX renting compute to Anthropic — hold the real leverage in the AI buildout, not the model makers."
tags:
- memory-chips
- hbm
- supply-chain
- spacex
- anthropic
- ai-infrastructure
status: stable
published_at: '2026-08-25T14:00:17+00:00'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-30T02:35:00Z'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-30T02:18:54Z'
sources:
- id: a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ
  resource: https://www.youtube.com/watch?v=_0XAJUI33VQ
  title: A Once in a Lifetime Opportunity is Coming
---

# Overview

David Carbutt argues the AI trade's binding constraint has quietly shifted from GPUs to memory. He opens with Elon Musk's 4 August SpaceX earnings-call answer that the current limiting factor on compute buildout is "memory," not chips or power — notable, Carbutt says, because Musk is one of the largest compute buyers on the planet.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ] Memory has historically been tech's least-respected business: a boom-bust cycle where rising prices trigger simultaneous new fab investment across the three dominant DRAM makers (Micron, Samsung, SK Hynix, ~90% of world DRAM supply), 3-4 year build lags cause supply to land after demand cools, and prices collapse — keeping memory stocks structurally cheap even in good years.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]

Carbutt lays out why this cycle looks different: memory supply is growing about 20% a year while Musk pegs demand growth at 200%+, driving spot prices up nearly 9x over the past year and NAND contract prices up 70-75% in a single quarter. Micron's HBM (the memory stacked beside AI chips) sold out through 2026, and Bloomberg reported AI server prices rising over 15% in early 2027 due to memory costs alone.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ] Two structural drivers won't reverse soon: each new Nvidia accelerator generation needs roughly 2.25x more memory than the last, and the industry's shift toward agentic AI (models holding hours of context and file history rather than a single query) is far more memory-hungry than chat use, with humanoid robots and self-driving cars forming a second, still-unpriced demand wave that must run models locally.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]

The video's second half pivots to leverage. Carbutt walks through Anthropic's May 2025 deal renting the entirety of SpaceX's Colossus 1 site in Memphis for $1.25B/month (~$15B/year) through 2029 — a landlord relationship complicated by SpaceX (as xAI/SpaceX AI) simultaneously shipping Grok Code and Grokbot, direct competitors to Claude Code and Anthropic's agent products. Carbutt's conclusion: whoever owns the physical compute site has more leverage than whoever owns the model, since a model can be rebuilt but a data center cannot be conjured — and in this case, the buyer (Anthropic) is helping fund a landlord that is also becoming a rival.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]

# Key points

- Elon Musk, 4 August SpaceX earnings call: "Limiting factor currently is memory" — not chips, power, land, or permits.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]
- Micron, Samsung, and SK Hynix control ~90% of world DRAM supply; Kioxia, SanDisk, and China's YMTC hold significant NAND share.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]
- Memory supply grows ~20%/year (new fabs, better process nodes); Musk says demand is growing 200%+/year. Spot prices up ~9x over the past year; NAND contract prices up 70-75% in one quarter.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]
- Micron's HBM sold out through 2026; SK Hynix confirmed the same for DRAM, NAND, and HBM as of October 2025; Bloomberg (22 Aug) reports AI server prices rising 15%+ due to memory costs, affecting Nvidia's Vera Rubin and Grace Blackwell systems.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]
- Memory-per-accelerator has grown ~2.25x in one Nvidia generation and ~3.5x across two; agentic AI workloads (long-running, multi-step tasks) are the most memory-intensive use case yet, ahead of the broader shift toward robotics/self-driving as a "second wave" of demand.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]
- Building a new HBM fab takes 3-5+ years; Samsung (13 July 2026) said it sees no meaningful extra industry supply through 2028; smartphone shipments are forecast to fall ~14% this year as memory is diverted to data centers, prompting Tim Cook (13 July) to call it a "hundred-year flood" on memory pricing and raise Mac/iPad prices.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]
- Tesla's own Terafab investment ($16.8B, phase one) won't meaningfully fix its chip/memory supply before 2030, illustrating how long physical capacity takes even for a well-funded buyer.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]
- Combined unfulfilled cloud order backlogs: Microsoft $678B, Amazon $496B (up from $164B in one quarter), Google Cloud $513.9B — over $1.5T in signed-but-undelivered infrastructure work.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]
- Anthropic rents all of SpaceX's Colossus 1 site (Memphis) for $1.25B/month through May 2029 (~$15B/year run rate), even as SpaceX (post xAI merger, "SpaceX AI") ships Grok Code and Grokbot as direct rivals to Claude Code and Anthropic's agent products.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]
- Carbutt's thesis: owning the physical site is the durable form of leverage in AI — a model can be rebuilt, a data center cannot be built quickly, so compute landlords (SpaceX in this case) hold power over their own tenants.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]

# Takeaways

Carbutt frames memory as the AI trade's most overlooked bottleneck: chip supply constraints have partly given way to a memory shortage that smartphone and PC makers are already absorbing, and that data-center operators will keep facing through at least 2028-2030 given multi-year fab lead times. Layered on top is a leverage argument about the AI stack itself — physical infrastructure owners (chipmakers, fab operators, and compute landlords like SpaceX) sit in a structurally stronger position than model companies that rent capacity from parties who can also become competitors.[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]

[^a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ]: "A Once in a Lifetime Opportunity is Coming", David Carbutt, YouTube, 2026-08-25 [Mirrored transcript](/references/a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ.md)

# Related topics

- [Anthropic & Amazon Make Bet of a LIFETIME](/topics/anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50.md) — same-series, Anthropic infrastructure thread — the compute-leasing/custom-silicon argument here gets its dedicated deep dive there
- [A Memory Chip Tsunami is About to Arrive.](/topics/a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90.md) — same-series continuation — the memory-bottleneck thesis this episode restates
- [We Haven't Seen This For 40 Years…](../../fx-evolution/topics/we-havent-seen-this-for-40-years-maNA8enBVgI.md) — shared theme, cross-bundle — the memory-bottleneck/compute-financing strain here and the widening AI-debt CDS there are the same AI-capex stress story from two angles
