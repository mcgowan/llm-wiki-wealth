---
type: Topic
title: Nobody is Ready for Palantir & NVIDIA.
description: "A four-layer map of the AI industry — compute, foundational models, orchestration, physical deployment — arguing the famous model companies may have the worst economics while Nvidia's monopoly captures today's dollars, Palantir's AIP claims the unnamed orchestration category, and Tesla's Optimus points to where value is ultimately kept."
tags:
- nvidia
- palantir
- ai-value-chain
- orchestration
- tesla-optimus
- foundational-models
status: stable
published_at: '2026-05-15T11:00:05+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-16T06:10:39Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-16T06:57:00Z'
sources:
- id: nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI
  resource: https://www.youtube.com/watch?v=3wUiQaU4_wI
  title: Nobody is Ready for Palantir & NVIDIA.
---

# Overview

David Carbutt argues that treating the AI race as a model-versus-model contest (OpenAI vs Anthropic, GPT vs Claude) misses the point — the model layer might be the worst business in the entire stack. He maps four layers: compute, foundational models, orchestration, and physical deployment. Compute captures the most dollars today: Nvidia's revenue jumped from $130 billion (FY2025, ~$115 billion data center) to $215 billion (FY2026, ~$193 billion data center), with 86–92% AI accelerator share and 70%+ gross margins built on scarcity — but the monopoly clock may have started ticking as Google (TPUs), Amazon (Trainium), and Meta design their own silicon, and AMD's Instinct line has passed $5 billion in annualized revenue. The model layer looks uncomfortable despite fame: Anthropic holds ~31% and OpenAI ~29% of global LLM revenue, with Anthropic at ~$30 billion ARR (30x growth in 15 months) and OpenAI at $20–25 billion, yet both are likely unprofitable, frontier training runs cost $1–10 billion, 30+ models have crossed GPT-4-class capability, and API prices have fallen ~90% — pushing the labs themselves to pivot toward agents and the layer above.[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]

That layer is orchestration — the software connecting models to actual tasks — which barely appears as a budget line item (2–3% of explicit AI spend) but carries enormous switching costs once workflows are built on it. Palantir has positioned most deliberately here: AIP sits on an ontology mapping a company's data, supply chain, counterparties, and compliance rules, driving US commercial revenue growth of 133% year over year with guidance above $3.2 billion for fiscal 2026; Microsoft fights for the territory via Copilot Studio distribution, and open-source frameworks like LangChain lag on enterprise readiness. The final layer, physical deployment, is where economics change categorically: Tesla's Optimus — dozens to low hundreds of units in testing, zero doing "completely useful work" per Musk in January 2026 — targets 1 million units/year at Fremont and 10 million long-term at $20–30k unit cost against a $60k/year human worker, implying a 1–2 year payback plus recurring service revenue at 20–30% of hardware cost annually. His thesis: money flows into compute, but it gets earned and kept in the physical layer.[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]

# Key points

- Nvidia FY2025 revenue: $130B (~$115B data center); FY2026: $215B (~$193B data center), with 86–92% AI accelerator market share and 70%+ gross margins built on H100/Blackwell scarcity.[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]
- Nvidia wins regardless of who wins the model race — OpenAI, Anthropic, and Google all train on its hardware — but hyperscaler custom silicon (Google TPUs, Amazon Trainium, Meta's roadmap) starts the clock on the monopoly.[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]
- AMD's Instinct lineup (MI300, MI350, MI450 sampling in 2026) has generated over $5B in annualized revenue with 5–11% share; Carbutt discloses he is invested in AMD.[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]
- Anthropic holds ~31% of global LLM revenue share (Q1 2026) and OpenAI ~29% — together ~60% of the market.[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]
- Anthropic is at ~$30B annualized revenue as of April 2026, up 30x in 15 months from $1B ARR in January 2025; OpenAI is at $20–25B — but both are likely unprofitable.[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]
- Training a single frontier model costs $1–10B; 30+ models have crossed GPT-4-class capability, open-source (Meta's Llama) gives it away free, and frontier API prices have dropped ~90% — the per-token cost of intelligence is heading toward marginal cost.[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]
- Orchestration — software that connects models to tasks, tools, multi-step reasoning, and failure handling — barely shows up in enterprise budgets (~2–3%), giving whoever claims the category first a switching-cost moat.[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]
- Palantir's AIP is an orchestration layer built on its ontology; connecting a model to it gives the model knowledge of supply chains, counterparties, compliance rules, and decision authority — driving 133% YoY US commercial growth and fiscal 2026 US commercial guidance above $3.2B (120%+ growth).[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]
- Microsoft attacks orchestration via distribution (Azure + Microsoft 365 + Copilot Studio); open-source frameworks (LangChain with 200k+ GitHub stars, LangGraph, CrewAI) aren't yet enterprise production-ready without heavy engineering.[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]
- Tesla's Optimus has dozens to low hundreds of units in internal factory testing as of early 2026, with Musk admitting in January 2026 that zero robots were doing completely useful work yet; targets are 1M units/year at Fremont and 10M/year long-term from Giga Texas at $20–30k unit cost.[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]
- Robot economics versus a $60k/year human manufacturing worker imply a conservative 1–2 year payback, plus recurring service revenue (training, maintenance, updates) of 20–30% of hardware cost annually; Tesla's FSD-derived real-world training data is a moat lab-only robotics firms can't replicate.[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]
- Spending split across the stack: ~80% of AI infrastructure spend flows to chips and data center hardware, 10–15% to foundational models, 2–3% to orchestration, and 3–5% to physical deployment — the earliest stage but with categorically different unit economics.[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]

# Takeaways

Carbutt's thesis from watching all four layers at once: money flows into the compute layer but gets earned and kept in the physical layer, with the software layers in between all pointing toward AI that does physical work in the world. That's why he sees the convergence of Tesla's Optimus, its supercomputers, FSD neural networks, and the xAI/Grok partnership as deliberate vertical integration to extract maximum value at the physical layer, and why Palantir's growth is "not a coincidence" — it's capturing value in a category enterprises haven't even named yet. He warns that compressing the layers into one narrative ("Nvidia is AI, OpenAI is AI") loses the actual shape of where the trillions end up.[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]

[^nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI]: "Nobody is Ready for Palantir & NVIDIA.", David Carbutt, YouTube, 2026-05-15 [Mirrored transcript](/references/nobody-is-ready-for-palantir-nvidia-3wUiQaU4_wI.md)

# Related topics

- [Palantir & NVIDIA Revealed the Blueprint](/topics/palantir-nvidia-revealed-the-blueprint-Ut8PVl7Sqng.md) — continuation — orchestration-layer value map behind the partnership
- [Chamath Said the UNTHINKABLE About Alex Karp](/topics/chamath-said-the-unthinkable-about-alex-karp-49f4xBh0hzg.md) — outcome — orchestration-layer thesis validated by sovereign OS launch
- [Where AI Value Accrues](../../theses/topics/where-ai-value-accrues.md) — shared-mechanism — four-layer value map mirrors the accrual thesis
- [Going ALL IN on A GIGANTIC $Trillion Opportunity](/topics/going-all-in-on-a-gigantic-trillion-opportunity-sSrLcF3TRec.md) — continuation — deployment-layer thesis formalized into the four-layer AI value map
- [Alex, Cathie and Dan Are Calling Something Gigantic](/topics/alex-cathie-and-dan-are-calling-something-gigant-QaXqY2FAQMk.md) — shared-mechanism — Tesla, Nvidia, Palantir as layers of one stack
