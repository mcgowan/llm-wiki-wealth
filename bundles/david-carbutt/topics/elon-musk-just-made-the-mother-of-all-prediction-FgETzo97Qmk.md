---
type: Topic
title: Elon Musk Just Made the MOTHER of All Predictions
description: "Jensen Huang explains why single-chip competitors can't match Nvidia's Vera Rubin full-system co-design (and why Groq joined Nvidia), while Elon Musk tells Peter Diamandis he's comfortable predicting the global economy 10x's in 10 years on AI and robotics."
tags:
- elon-musk
- jensen-huang
- nvidia
- vera-rubin
- ai-economy
- groq
status: stable
published_at: '2026-03-12T20:59:17+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-16T06:10:39Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-16T07:10:00Z'
sources:
- id: elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk
  resource: https://www.youtube.com/watch?v=FgETzo97Qmk
  title: Elon Musk Just Made the MOTHER of All Predictions
---

# Overview

David Carbutt pairs two clips: Jensen Huang on why Nvidia's Vera Rubin system is "modulo something close to impossible" for competitors to match, and Elon Musk making what Carbutt calls the mother of all predictions about the global economy. Huang's argument is that Moore's Law is done bailing out chip companies — transistor count only doubled between Hopper and Blackwell — so the only way to keep up with 10x model-size growth, token growth, and cost declines is full-system co-design: chip, networking, switches, rack, cooling, and software built together. Point-to-point single-chip architectures need five to nine hops to pass tokens where Nvidia's switched all-to-all fabric needs one, and mixture-of-experts models make every layer an all-to-all layer, so those hops compound. Carbutt layers on the flywheel: model builders design for the most pervasive architecture, which drives more Nvidia purchases — "probably the strongest moat in semiconductors right now, and I'm not sure it's even close."[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]

The second clip is Musk with Peter Diamandis. Musk frames Earth's entire electricity usage as roughly a billionth of the sun's output, so even scaling energy harnessed by a factor of a million only captures a millionth of solar output — a growth ceiling far beyond comprehension — and says superintelligent AI plus robots will raise economic output by incomprehensible orders of magnitude, making humans a microscopic minority of intelligence in the solar system. His concrete call: absent world war, the economy is 10 times its current size in 10 years — a prediction he calls "fairly comfortable." Carbutt finds it plausible given AI already compressing timelines in drug discovery, coding, legal review, and financial modeling, and argues the real bottleneck is no longer technology but geopolitics, regulation, and power build-out.[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]

# Key points

- Transistor count between Nvidia's Hopper and Blackwell only doubled — Moore's Law gains are shrinking every generation, forcing full-stack co-design to overcome it.[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]
- Huang: if you're building one chip at a time, the probability of keeping up with Vera Rubin is very low — "not a one-chip-wonder thing"; Amdahl's Law gets in the way of just building a faster XPU.[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]
- Networking is the killer: Nvidia GPUs reach any other GPU in one hop through a switch, while point-to-point torus designs need five to nine hops per token pass — devastating for mixture-of-experts models where every layer is all-to-all.[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]
- Huang insists Nvidia's chips are ASICs — he was employee ~150 at LSI Logic, the first ASIC company — and Nvidia is fundamentally a systems company, more at home in front of a Vera Rubin rack than a chip.[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]
- On the Groq deal: Huang says the Groq team concluded there was "no nook and cranny to fit into" against Nvidia's full stack and chose to join, bringing specialized-inference expertise while removing a potential competitor.[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]
- The chicken-and-egg flywheel: model builders shape models to fit the most pervasive processor, and models designed for Nvidia drive more Nvidia adoption — Carbutt calls it the strongest moat in semiconductors.[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]
- Musk's energy framing: Earth's current electricity usage is roughly a billionth of the sun's output; a million-fold increase in energy harnessed would still be only about a millionth of solar output.[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]
- Musk: an intelligence using a million times civilization's electricity "will solve everything you can possibly think of," including longevity; humanity becomes a microscopic minority of intelligence on the planet and in the solar system.[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]
- The headline prediction: barring world war, the global economy is 10x its current size in 10 years — implying triple-digit GDP growth rates within 5-plus years — which Musk calls a fairly comfortable prediction.[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]
- Musk models AI progress as a series of overlapping, connected S-curves — breakthrough, exponential growth, linear zone, logarithmic returns, then another breakthrough.[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]
- Carbutt's supporting evidence: AI is compressing drug discovery from 5 years to months and weeks of team coding into hours, with the same pattern in legal review, financial modeling, and content production.[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]
- Carbutt's caveat: the bottleneck is now geopolitics, regulation, and whether power grids and data centers get built fast enough — a gap between countries that will define the next decade.[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]

# Takeaways

Carbutt's conclusion is that Nvidia's hardware lead is almost impossible to close — the moat is systemic, not a chip-speed race — and that all this compute needs somewhere to go, which is where Musk's 10x-economy call comes in. He judges the S-curve framing more realistic than either "AI hits a wall" or "AI goes to infinity," finds 10x-in-a-decade "less crazy" once efficiency gains compound across every sector simultaneously, and flags that whether nations build grids and data centers fast enough is the deciding variable.[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]

[^elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk]: "Elon Musk Just Made the MOTHER of All Predictions", David Carbutt, YouTube, 2026-03-12 [Mirrored transcript](/references/elon-musk-just-made-the-mother-of-all-prediction-FgETzo97Qmk.md)

# Related topics

- [Cathie Wood Makes a HUGEEEEE Prediction](/topics/cathie-wood-makes-a-hugeeeee-prediction-jKaFAn-2c9U.md) — shared-mechanism — Musk's 10x-economy call parallels ARK's 7% growth
- [Elon Musk: Nobody's Ready for What's Coming](/topics/elon-musk-nobody-s-ready-for-what-s-coming-i2Hd-F2P1ek.md) — same-series continuation — the 10x-economy-in-10-years prediction becomes an essay
- [NVIDIA CEO Leaves CNBC Speechless](/topics/nvidia-ceo-leaves-cnbc-speechless-zdocj0mx2-I.md) — shared-mechanism — Groq folding into the Vera Rubin platform story
- [NVIDIA CEO: A 50X is Coming](/topics/nvidia-ceo-a-50x-is-coming-OuXcabXivy4.md) — follow-up — whole-system co-design argument deepened via the Dwarkesh interview
