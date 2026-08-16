---
type: Topic
title: 'Elon Musk: This Will be COLOSSAL!'
description: "Analysis of SpaceX's January 2026 FCC filing for up to 1 million AI-compute satellites: why data-center heat and grid limits push compute to orbit, the radiator and radiation math, SpaceX's launch-cost and vertical-integration moat after acquiring xAI, and why training — not inference — is the workload that fits."
tags:
- spacex
- space-data-centers
- starlink
- ai-infrastructure
- xai
- data-center-cooling
status: stable
published_at: '2026-05-03T12:35:11+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-16T06:10:39Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-16T16:50:00Z'
sources:
- id: elon-musk-this-will-be-colossal-2OS4LJd71CM
  resource: https://www.youtube.com/watch?v=2OS4LJd71CM
  title: 'Elon Musk: This Will be COLOSSAL!'
---

# Overview

David Carbutt analyzes SpaceX's January 2026 FCC filing to deploy up to 1 million satellites supporting AI compute in orbit — a filing he argues the AI infrastructure conversation has largely ignored even though "the physics and the economics are sitting ready." He builds the case from data-center thermodynamics: power usage effectiveness (PUE) averages ~1.5-1.6 globally, meaning 50-60% overhead on every AI workload, and even best-in-class operators like Google (fleet average ~1.09) burn 9 cents of overhead per compute dollar. AI racks of 500-1,000W GPUs are effectively giant electric heaters, terrestrial data-center electricity demand is projected to roughly double by 2035, and SpaceX's filing frames Earth's grid ceiling as the limit on AI scaling. In orbit, waste heat radiates into a ~3 Kelvin vacuum at no operational cost, so the filing claims orbital data centers could theoretically approach a PUE near 1.0.[^elon-musk-this-will-be-colossal-2OS4LJd71CM]

Carbutt then stress-tests the idea. Stefan-Boltzmann math means a radiator sheds only a few hundred watts per square meter at chip temperatures (~77°C), so one megawatt of waste heat needs on the order of 1,000-1,200 square meters of radiator — acres of launched mass for a real training cluster. Radiation causes bit flips and shortens chip life; current GPUs like Nvidia's H100 aren't radiation-hardened, hardened chips lag commercial ones by 5-10 years, and SpaceX's answer is rapid replacement on 5-7-year satellite lifespans. Latency physics (20-50ms minimum round trips) rules out edge-sensitive inference. What makes SpaceX uniquely positioned is launch cost — Falcon 9 in the low thousands of dollars per kilogram, Starship targeting hundreds — plus unprecedented vertical integration: after completing its acquisition of xAI in early February 2026 (a combined entity valued around $1 trillion), SpaceX owns the rockets, launch sites, the AI model company, and the Starlink laser mesh, a stack no hyperscaler can replicate.[^elon-musk-this-will-be-colossal-2OS4LJd71CM]

# Key points

- In January 2026, SpaceX filed with the FCC to deploy up to 1 million satellites designed to support AI compute in orbit — a filing Carbutt says the AI infrastructure giants haven't engaged with.[^elon-musk-this-will-be-colossal-2OS4LJd71CM]
- PUE baseline: world average ~1.5-1.6 (50-60% overhead per unit of compute); Google's fleet averages ~1.09 and Meta's best facilities are similar — still 9 cents of overhead per compute dollar.[^elon-musk-this-will-be-colossal-2OS4LJd71CM]
- AI density drives the problem: GPUs draw roughly 500-1,000 watts per card, run near full capacity for weeks or months, and terrestrial data-center electricity demand is projected to roughly double by 2035 to over 1,000 TWh.[^elon-musk-this-will-be-colossal-2OS4LJd71CM]
- In the ~3 Kelvin vacuum, waste heat leaves by radiation at no ongoing cost; the filing claims orbital data centers could theoretically approach PUE near 1.0, though this is undemonstrated at scale.[^elon-musk-this-will-be-colossal-2OS4LJd71CM]
- The radiator catch: at ~77°C chip temperatures a panel sheds only a few hundred watts per square meter, so 1 MW of waste heat needs ~1,000-1,200 square meters of radiator — a small office building's footprint per megawatt, and radiator mass costs money to launch.[^elon-musk-this-will-be-colossal-2OS4LJd71CM]
- Launch economics: traditional rockets cost several thousand to $10,000+ per kg to LEO; Falcon 9 brought commercial costs to the low thousands, and Starship targets hundreds of dollars per kg.[^elon-musk-this-will-be-colossal-2OS4LJd71CM]
- Vertical integration moat: SpaceX builds the rockets, runs launch sites, handles regulatory approvals, and controls the supply chain; Amazon buys launches, Microsoft has no launch capability, Google has no meaningful satellite play.[^elon-musk-this-will-be-colossal-2OS4LJd71CM]
- In early February 2026, SpaceX completed its acquisition of xAI, creating a combined entity valued around $1 trillion — orbital compute, the AI model company, the rockets, and the Starlink laser mesh as pieces of one play.[^elon-musk-this-will-be-colossal-2OS4LJd71CM]
- Latency limits: LEO round trips run 20-50ms minimum versus single digits for a same-city terrestrial data center, so orbital compute cannot compete for real-time voice AI, autonomous systems, or edge inference — "the physics won't allow it."[^elon-musk-this-will-be-colossal-2OS4LJd71CM]
- Radiation reality: orbit delivers meaningful doses causing bit flips and degradation; H100-class GPUs aren't radiation-hardened, hardened chips lag commercial performance by 5-10 years, and SpaceX proposes cycling satellites on 5-7-year lifespans instead of building for durability.[^elon-musk-this-will-be-colossal-2OS4LJd71CM]
- The workload that fits: foundation-model training — weeks-to-months at near-100% utilization, power-hungry, thermally intense, and latency-tolerant (gradient updates don't care about 40ms vs 5ms) — is where orbital solar power and passive cooling change the break-even math.[^elon-musk-this-will-be-colossal-2OS4LJd71CM]

# Takeaways

Carbutt concludes the strongest version of the orbital-compute argument is a narrow one: not a replacement for terrestrial data centers, but a training-workload play where continuous solar power and free radiative cooling could meaningfully beat grid-constrained Earth economics. The path from FCC filing to operational orbital clusters is "long, congested, and uncertain," but the physics works, the launch-cost economics are unlike anyone else's, and the rocketry-models-satellites integration is without precedent in tech — so if it lands, the AI infrastructure question becomes who controls the compute running outside the grid entirely.[^elon-musk-this-will-be-colossal-2OS4LJd71CM]

[^elon-musk-this-will-be-colossal-2OS4LJd71CM]: "Elon Musk: This Will be COLOSSAL!", David Carbutt, YouTube, 2026-05-03 [Mirrored transcript](/references/elon-musk-this-will-be-colossal-2OS4LJd71CM.md)

# Related topics

- [Elon Musk’s Making a HUGE New Partnership!](/topics/elon-musks-making-a-huge-new-partnership-e5-Y7_DlvjQ.md) — same-series — the orbital-compute physics case Suncatcher joins
- [No One Understands What Elon Just Said About 2026](/topics/no-one-understands-what-elon-just-said-about-202-NadCFjOIBXY.md) — same-series continuation — 2-3 year space data-center claim becomes FCC filing
- [Tom Lee Drops MASSIVE Prediction](/topics/tom-lee-drops-massive-prediction-XFRu_n7FSYg.md) — same-series continuation — the million-satellite Dyson-swarm filing first surfaced here
- [THIS Problem Is Killing Elon's Dream](/topics/this-problem-is-killing-elon-s-dream-j_AYCaGZvgo.md) — counterpoint — power-density and cooling math favors Earth until 2035
- [Brad Gerstner & Cathie Wood Explain Why This Changes EVERYTHING](/topics/brad-gerstner-cathie-wood-explain-why-this-chang-JC02wZN_-yk.md) — follow-up — the space data-center teaser becomes SpaceX's million-satellite filing
- [Elon Musk’s Build Something INSANE!!](/topics/elon-musks-build-something-insane-3W7J9Utvr7c.md) — follow-up — SpaceX orbital-compute play becomes the million-satellite FCC filing
- [Elon Musk is Going FULL SEND on New Project](/topics/elon-musk-is-going-full-send-on-new-project-RJmNcDvo9ok.md) — same-series continuation — lunar AI-satellite ambitions formalized in the million-satellite FCC filing
- [Elon Musk’s About to Build a JUGGERNAUT!](/topics/elon-musks-about-to-build-a-juggernaut-8yu9G7iCWXQ.md) — continuation — the million-satellite compute filing analyzed
