---
type: Topic
title: Every Major Tech Company is At Risk
description: "Deep dive on the AI hardware choke point beneath the $1.3 trillion infrastructure buildout: TSMC makes ~90% of advanced AI chips on geopolitically contested Taiwan, ASML's ~70 EUV machines a year cap expansion, and Huawei's 7nm Kirin chip shows export controls slow but don't stop China."
tags:
- tsmc
- taiwan-risk
- asml
- chip-export-controls
- huawei
- ai-capex
- sovereign-ai
status: stable
published_at: '2026-04-21T11:00:28+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-16T06:10:39Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-16T06:54:00Z'
sources:
- id: every-major-tech-company-is-at-risk-LfXvDkyLvXk
  resource: https://www.youtube.com/watch?v=LfXvDkyLvXk
  title: Every Major Tech Company is At Risk
---

# Overview

David Carbutt argues the AI race story Silicon Valley tells — a battle of models, benchmarks, and intellectual firepower — is dangerously incomplete, because underneath every model sits hardware made almost entirely by TSMC, which produces roughly 90% of the world's advanced AI chips on an island China considers a breakaway province. He builds a "compute supply chain stack" mental model: AI models on top, then US-based chip design (Nvidia, AMD, Google TPUs), then fabrication (TSMC dominant at 3–5nm, with Samsung at roughly a tenth of its advanced-node share), then equipment (ASML's EUV lithography machines — 180 tons, $150–400 million each, about 70 built per year, the hard ceiling on global expansion), then raw materials where Japan and China hold their own choke points. The surprise finding from his research: advanced packaging (TSMC's CoWoS) became a bigger bottleneck than fabrication itself, with Nvidia locking up 50–70% of capacity through 2027. All of this underpins the $1.3 trillion the world's largest tech companies (Microsoft alone pledging $80 billion) have committed to AI infrastructure — an investment thesis with a single point of failure baked into its foundation.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]

The risk analysis spans a Bloomberg Economics estimate of ~$10 trillion in year-one global cost from a Taiwan conflict, plus non-military threats: earthquakes (the 1999 Chi-Chi quake disrupted TSMC for weeks), energy or gas shortages, and talent flight. He recounts the October 2022 US chip ban and its embarrassment eleven months later, when Huawei's Mate 60 Pro appeared with a 7nm Kirin 9000S made by SMIC using DUV multi-patterning — proof controls impose friction but don't stop progress. He takes the efficiency counterargument seriously (DeepSeek-style frontier performance for ~$6 million on restricted chips) but answers with Jevons paradox: cheaper inference expands demand, and even efficient models still train on Nvidia chips built on TSMC silicon. Two AI ecosystems are forming — the Western TSMC/ASML/Nvidia/SK Hynix stack versus China's SMIC/Huawei stack — while "sovereign AI" pushes still bottom out at the same choke points, and Arizona fabs run a generation behind at ~50% higher wafer cost.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]

# Key points

- The world's largest tech companies have committed $1.3 trillion to AI infrastructure over the next several years, with Microsoft alone pledging $80 billion and Google, Amazon, and Meta all accelerating.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]
- TSMC produces roughly 90% of the world's advanced AI chips; the nearest competitor, Samsung, holds about a tenth of TSMC's share at the most advanced (3–5nm) nodes.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]
- ASML's EUV lithography machines — a year to build, 180 tons, $150–400 million each, ~70 made per year — are the physical ceiling on how fast the world can expand advanced chip production.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]
- Advanced packaging (TSMC's CoWoS) has become a bigger bottleneck than fabrication; Nvidia has locked up 50–70% of all CoWoS capacity through 2027, leaving AMD and the hyperscalers fighting over the rest.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]
- Bloomberg Economics estimates a full Taiwan conflict would cost the global economy ~$10 trillion in year one — roughly 10% of world GDP, comparable to the Great Depression.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]
- Non-military risks are also live: Taiwan's seismic zone (the 1999 Chi-Chi earthquake disrupted TSMC production for weeks and spiked chip prices), energy or specialty-gas shortages, and engineer talent flight that could halt advanced production within weeks.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]
- The October 2022 US chip ban aimed to keep China two generations behind, but by August 2023 Huawei's Mate 60 Pro shipped with SMIC's 7nm Kirin 9000S — built without EUV via DUV multi-patterning, at ~50% yields versus TSMC's early-7nm ~76% and roughly double the wafer cost.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]
- The efficiency counterthesis: a Chinese lab's R1 model matched OpenAI's best reasoning benchmarks, reportedly trained for ~$6 million on restricted H800 chips using mixture-of-experts and memory-compression innovations.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]
- Carbutt's rebuttal is Jevons paradox: cheaper inference expands AI use and pulls hardware demand back up, and efficiency is downstream of the hardware — R1 still trained on Nvidia chips made from TSMC silicon.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]
- TSMC's $100 billion Arizona campus won't carry a meaningful fraction of capacity this decade: the fabs run a process node behind Taiwan, cost ~50% more per wafer, and the accumulated process knowledge took 35 years to build; the $52 billion CHIPS Act timeline is late-2020s at best, more likely early 2030s.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]
- Jensen Huang says he'd love the American tech stack to represent 90% of the world's AI and calls a split into incompatible regional stacks "a very bad outcome" for national security; sovereign AI adds 10–30% to deployment costs yet still depends on TSMC chips — sovereignty above the hardware layer, not through it.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]
- TSMC has a documented "scorched earth" contingency to render its most advanced equipment inoperable before hostile control; founder Morris Chang has suggested seized fabs would be inoperable to an adversary.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]

# Takeaways

Carbutt's honest bottom line: everyone building the $1.3 trillion AI stack is betting the hardware foundation holds — Taiwan stays stable, TSMC keeps producing, ASML keeps shipping — and the base case is probably stability, but the downside isn't a bad quarter, it's a restructuring of global technological power taking decades to recover from. Markets underprice the risk not because it's secret but because it's hard to model. He concedes his choke-point thesis needs revisiting if algorithmic breakthroughs let frontier models train on mid-tier hardware, but reads that as some time away; the question he leaves viewers with is what the AI race is actually racing for if the track itself can disappear.[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]

[^every-major-tech-company-is-at-risk-LfXvDkyLvXk]: "Every Major Tech Company is At Risk", David Carbutt, YouTube, 2026-04-21 [Mirrored transcript](/references/every-major-tech-company-is-at-risk-LfXvDkyLvXk.md)

# Related topics

- [Chamath & Cathie Wood: America’s About to GO OFF](/topics/chamath-cathie-wood-americas-about-to-go-off-C5FQrDBGuG4.md) — shared-mechanism — TSMC fab geopolitics and chip chokepoint economics
- [Nobody Sees What Tesla's Just Did to Nvidia](/topics/nobody-sees-what-tesla-s-just-did-to-nvidia-5NkUq28qXBs.md) — shared-mechanism — TSMC/ASML fab chokepoint the 2nm Terafab must beat
- [Joe Rogan Drops MASSIVE Warning on AI](/topics/joe-rogan-drops-massive-warning-on-ai-iUmglaa4zsY.md) — counterpoint — Carbutt argues against tightening the export controls Huawei already survives
- [Elon Musk Just Make Bonkers Announcement](/topics/elon-musk-just-make-bonkers-announcement-0HqRv0GUtM4.md) — shared-mechanism — Terafab attacks the same fab-concentration choke point onshore
- [Nobody is Talking About This Major Robotics Bottleneck](/topics/nobody-is-talking-about-this-major-robotics-bott-E_cEMzbPXUI.md) — shared-mechanism — TSMC/ASML as the parallel concentrated-supply choke point
