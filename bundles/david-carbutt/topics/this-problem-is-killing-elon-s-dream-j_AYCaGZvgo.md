---
type: Topic
title: THIS Problem Is Killing Elon's Dream
description: "Reaction to Dylan and Dwarkesh Patel on AI's real bottleneck: in a chip-constrained world, space data centers are a 2035 play not a 2026 one, power density and exotic cooling favor Earth, and Nvidia's 8-to-72 GPU rack-scale leap still trails Google's thousands-chip TPU pods."
tags:
- ai-infrastructure
- space-data-centers
- nvidia
- google-tpu
- dylan-patel
- chip-supply
status: stable
published_at: '2026-03-17T19:52:46+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-16T06:10:39Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-16T17:04:30Z'
sources:
- id: this-problem-is-killing-elon-s-dream-j_AYCaGZvgo
  resource: https://www.youtube.com/watch?v=j_AYCaGZvgo
  title: THIS Problem Is Killing Elon's Dream
---

# Overview

David Carbutt reacts to a conversation between chip commentators Dylan and Dwarkesh Patel (cousins, he notes) on what actually bottlenecks AI. Their core framing: in a chip-constrained world, the only thing that matters is getting chips racked and producing tokens as soon as possible — energy costs (10-15% of cluster cost today), cooling efficiency, and construction timelines are secondary dials to optimize later, perhaps around 2035 once ASML, Zeiss, Lam Research, Applied Materials, and the fabs catch up and Nvidia-style 70%+ margins compress. That is why Elon Musk's space data centers, though a classic Musk 10x swing in the spirit of SpaceX and the Gigafactory, are "not this decade": the 10x gain only materializes when Earth's resources get contentious and chips are no longer the binding constraint.[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]

The technical middle section explains why space makes the physics harder, not easier: AI chips run at roughly 1 watt per square millimeter of die area, and pushing to 2 W/mm² yields maybe 20% more performance — a humongous win of more tokens per manufactured wafer — but demands exotic cold plates, complicated liquid cooling, or immersion, all of which are solved problems on Earth and far more difficult in zero gravity, where radiating heat into vacuum only goes so far. The final segment covers scale-up domains: communication runs terabytes per second within a rack but drops to gigabytes across distance, Nvidia's Blackwell/NVL72 expanded the fast zone from 8 GPUs to 72 per rack, yet Google's TPU pods have connected thousands of chips (4,000-9,000) at high speed since TPU v4 — a ground-up architectural edge behind Gemini's training efficiency.[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]

# Key points

- In a chip-constrained world, all that matters is getting chips producing tokens ASAP; Meta, Google, Microsoft, and xAI are all fighting over the same Nvidia supply.[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]
- Energy is only 10-15% of cluster costs today; optimizing it makes sense around 2035, when suppliers catch up, ASICs spread, Nvidia's 70%+ margins compress, and energy could reach 30% of cluster cost.[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]
- The Patels' Musk thesis: "Elon doesn't win by doing 20% gains... Elon wins when he swings for the fences and does 10x gains" — space data centers are potentially that 10x, but not this decade.[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]
- Current AI chip power density is ~1 W per mm² of die area; doubling to 2 W/mm² gives maybe only 20% more performance but ~20% more tokens per wafer — billions of dollars of extra compute from the same manufacturing output.[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]
- Higher density requires exotic cooling — complex cold plates, advanced liquid cooling, possibly immersion — which is harder in space than on Earth, where hyperscalers and firms like Equinix already deploy liquid-cooled racks.[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]
- The Stefan-Boltzmann radiative-cooling argument for space gets rebutted in the clip: you can't run chips hotter, only denser, and extracting heat from dense silicon is the hard part.[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]
- Communication hierarchy: within a chip is fastest, within a rack is terabytes per second, across a data center or country it falls to gigabytes or hundreds of gigabytes per second.[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]
- Nvidia's Blackwell NVL72 moved the scale-up domain from 8 GPUs (H100 server) to 72 GPUs per rack at terabyte speeds, with gen-on-gen speed doubling — the domain expansion being the key innovation.[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]
- Google's TPU scale-up domain has been in the thousands since TPU v4 — pods of 4,000 (up to ~9,000) chips in the fast zone — a fundamentally different architecture that helps explain Gemini's training efficiency.[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]
- Larger fast-communication zones matter because big models must be split across chips that constantly share data; the bigger the fast zone, the larger and more efficient the training run.[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]
- Carbutt's near-term playbook from the clip: push power density on Earth, improve cooling, rack chips faster — the crossover where space or exotic architectures make sense is likely years away.[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]

# Takeaways

Carbutt's takeaway is blunt: AI compute is still chip-constrained, and until that changes, everything else — space data centers, exotic new architectures — is a distraction; the companies winning right now are the ones solving "the boring engineering problems on Earth today." He accepts the Patels' framing that Musk's space-compute dream is real but mistimed — a legitimate 10x play whose window opens closer to 2035 — while flagging Google's pod-scale interconnect lead as an underappreciated structural advantage over Nvidia's rack-scale approach.[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]

[^this-problem-is-killing-elon-s-dream-j_AYCaGZvgo]: "THIS Problem Is Killing Elon's Dream", David Carbutt, YouTube, 2026-03-17 [Mirrored transcript](/references/this-problem-is-killing-elon-s-dream-j_AYCaGZvgo.md)

# Related topics

- [Elon Musk’s Making a HUGE New Partnership!](/topics/elon-musks-making-a-huge-new-partnership-e5-Y7_DlvjQ.md) — counterpoint — space data centers as a 2035 play, not 2026
- [No One Understands What Elon Just Said About 2026](/topics/no-one-understands-what-elon-just-said-about-202-NadCFjOIBXY.md) — counterpoint — Patels argue space data centers are 2035 not 2026
- [Elon Musk: This Will be COLOSSAL!](/topics/elon-musk-this-will-be-colossal-2OS4LJd71CM.md) — counterpoint — power-density and cooling math favors Earth until 2035
- [Elon Musk’s Build Something INSANE!!](/topics/elon-musks-build-something-insane-3W7J9Utvr7c.md) — counterpoint — Dylan Patel's case that space data centers are a 2035 play
- [Nobody's Ready for This EXPLOSION in Growth!](/topics/nobody-s-ready-for-this-explosion-in-growth-nqITPvsUJrI.md) — shared-mechanism — CoreWeave confirms bottlenecks beyond GPUs: memory, power, networking
- [SpaceX Just Made the Biggest Bet in AI History](/topics/spacex-just-made-the-biggest-bet-in-ai-history-FxBUX26ko5Q.md) — counterpoint — SpaceX prices the orbital-compute dream Patel called premature at $1.75T
- [Elon Musk & NVIDIA CEO: Major New Developments!](/topics/elon-musk-nvidia-ceo-major-new-developments-KOxMV3gMEl4.md) — counterpoint — Patel's case that orbital compute loses to Earth on power density
- [Elon vs Honeywell CEO on Energy Future](/topics/elon-vs-honeywell-ceo-on-energy-future-ymztand0-S4.md) — counterpoint — Patel's power-density math sides with gas-first Earth over orbital solar
