---
type: Topic
title: A Memory Chip Tsunami is About to Arrive.
description: "Explainer on why memory — HBM, DRAM, SRAM, GDDR, LPDDR, NAND — is the under-appreciated bottleneck of the AI buildout, arguing agentic AI, edge robotics, and Musk's Terafab make memory suppliers like Micron, SK Hynix, and Samsung strategic infrastructure rather than cyclical commodities."
tags:
- memory-chips
- hbm
- micron
- ai-infrastructure
- agentic-ai
- terafab
status: stable
published_at: '2026-05-20T11:00:32+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-16T06:10:39Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-16T16:46:05Z'
sources:
- id: a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90
  resource: https://www.youtube.com/watch?v=Kbb7CAuKb90
  title: A Memory Chip Tsunami is About to Arrive.
---

# Overview

David Carbutt argues that while the AI race is usually framed around GPUs, accelerators, and data centers, the less glamorous but equally decisive front is memory — the physical hardware that stores, moves, and delivers the data AI systems need to think. Crediting an article by Sern Basher (a client of his), he walks through why AI is memory-hungry: a typical large model with roughly 400 billion weights consumes about 800 GB just to hold the model, each busy conversation can add another 50-200 GB of key-value cache and context, and multiplying across thousands or millions of simultaneous users pushes a single data center into tens of terabytes of active memory. Compute power on a slide deck means nothing if data cannot reach the chip — low memory bandwidth leaves an AI chip "like a Ferrari with an empty gas tank."[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]

The video then tours the whole memory stack — HBM's vertically stacked, GPU-adjacent skyscrapers; DRAM as the warehouse; SRAM cache as the workbench; GDDR for gaming and local AI; LPDDR for phones, cars, and robots; NAND as the library — and argues the economics of memory have structurally changed. HBM is specialized, scarce, and hard to manufacture, and advanced packaging like TSMC's CoWoS has itself become a supply-chain bottleneck, giving Micron, SK Hynix, and Samsung pricing power and strategic importance they never had as cyclical commodity vendors. Looking forward, he identifies agentic AI as a "memory multiplier," edge AI and robotics as memory leaving the data center, space-based AI as a new frontier, and Elon Musk's Terafab as a potential long-term competitive threat to external memory suppliers.[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]

# Key points

- A typical large AI model today has roughly 400 billion weights, taking about 800 GB of memory — roughly 200 high-definition movies — before any user context is added.[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]
- One busy conversation can need another 50-200 GB for history, uploaded documents, and the key-value cache; multiplied across users, one data center may need tens of terabytes just to keep conversations flowing.[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]
- Memory bandwidth is the binding constraint: a chip can only calculate on data it can access, so theoretical compute is meaningless if data is "stuck in traffic."[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]
- HBM stacks memory vertically next to the GPU; a single modern AI chip can be paired with 100-200 GB of it, and Nvidia, AMD, Google, Amazon, Meta, Microsoft, and Broadcom all depend on it.[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]
- HBM's manufacturing difficulty makes Micron, SK Hynix, and Samsung strategic infrastructure suppliers with pricing power, no longer cyclical commodity businesses.[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]
- Advanced 2.5D packaging — especially TSMC's CoWoS — has become a major AI supply-chain bottleneck: even with the best chip and HBM, you cannot ship without packaging capacity.[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]
- The rest of the stack each has a role: DRAM as the big warehouse, SRAM cache as the workbench (fast but silicon-expensive), GDDR for gaming GPUs and local AI experimentation, LPDDR for power-constrained phones, cars, glasses, and robots, and NAND as cheap dense storage for training data, checkpoints, and logs.[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]
- Agentic AI is a step-change demand vector: per the Micron narrative he cites, each active agent could require 5-10x more memory than a typical chatbot interaction, and demand compounds — more users times more agents times more tasks times longer persistence.[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]
- Persistent agents keep working after the user leaves — monitoring inboxes, codebases, financial models — so memory demand may grow discontinuously rather than linearly.[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]
- Edge AI and physical AI (humanoid robots, autonomous vehicles with eight cameras plus radar) make memory a real-time safety issue, requiring fast, power-efficient, reliable local memory.[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]
- Future technologies — MRAM, ReRAM, phase-change memory, 3D DRAM, compute-in-memory, and radiation-hardened memory for space-based AI — are promising, but he expects the problem to be solved across the whole stack, not by one miracle technology.[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]
- Elon Musk's Terafab project — bringing logic, memory, packaging, and testing under one roof (announced with Intel involvement) — is framed as evidence memory is a gating constraint on AI, robotics, and space data centers, and a potential long-term threat to external memory suppliers.[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]

# Takeaways

Carbutt's conclusion is that memory has been transformed from a background commodity into a core scaling constraint — a "governor on AI growth" — meaning the key question is no longer just how many GPUs will be built, but how many persistent AI workers the world will run and how much memory each needs to think, remember, reason, and act. He positions memory makers, above all Micron alongside SK Hynix and Samsung, as beneficiaries who help define how large the AI wave can get, while flagging that Musk's vertical-integration bet with Terafab shows even the biggest players see memory as too important to leave to outside suppliers.[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]

[^a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90]: "A Memory Chip Tsunami is About to Arrive.", David Carbutt, YouTube, 2026-05-20 [Mirrored transcript](/references/a-memory-chip-tsunami-is-about-to-arrive-Kbb7CAuKb90.md)

# Related topics

- [Chamath Makes HUGE Predictions!](/topics/chamath-makes-huge-predictions-C5iqtApAd2k.md) — shared-mechanism — capital moving into silicon, storage, and actuation layers
- [Nobody's Ready for This EXPLOSION in Growth!](/topics/nobody-s-ready-for-this-explosion-in-growth-nqITPvsUJrI.md) — same-series continuation — HBM bottleneck becomes the memory thesis
- [$700 Billion Bet Behind AGI is Completely Wrong](/topics/700-billion-bet-behind-agi-is-completely-wrong-ePWLD6YxiPc.md) — same-series continuation — the HBM/memory bottleneck argument gets its deep dive
- [Elon + NVIDIA CEO: Prepare for FK'in HUGE GROWTH!!](/topics/elon-nvidia-ceo-prepare-for-fk-in-huge-growth-v03UhecUzSU.md) — follow-up — the memory-supply-chain strain gets a dedicated explainer
- [Chamath and Dan Ives Drop a Massive Warning](/topics/chamath-and-dan-ives-drop-a-massive-warning-z8a4RCvBH3U.md) — continuation — memory named a derivative beneficiary, then argued as strategic infrastructure
- [A Once in a Lifetime Opportunity is Coming](/topics/a-once-in-a-lifetime-opportunity-is-coming-5e6BVYXX1Lw.md) — outcome — Morgan Stanley quantifies memory at 26% of the Vera Rubin rack
- [Elon Musk Just Make Bonkers Announcement](/topics/elon-musk-just-make-bonkers-announcement-0HqRv0GUtM4.md) — shared-mechanism — Terafab as a driver of the memory-supply squeeze
- [A Once in a Lifetime Opportunity is Coming](/topics/a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ.md) — same-series continuation — the memory-bottleneck thesis restated, paired with a compute-landlord leverage argument
