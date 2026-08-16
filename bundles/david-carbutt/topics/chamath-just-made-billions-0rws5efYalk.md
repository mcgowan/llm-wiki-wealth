---
type: Topic
title: Chamath Just Made BILLIONS!!!
description: "Nvidia's ~$20B licensing deal with Groq vindicates Chamath Palihapitiya's decade-long non-consensus bet on high-school-dropout founder Jonathan Ross — the TPU's creator — whose SRAM-based decode architecture targets AI inference's memory-bandwidth bottleneck."
tags:
- chamath-palihapitiya
- groq
- nvidia
- jonathan-ross
- google-tpu
- ai-inference
status: stable
published_at: '2026-01-05T16:22:56+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-16T06:10:39Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-16T07:25:00Z'
sources:
- id: chamath-just-made-billions-0rws5efYalk
  resource: https://www.youtube.com/watch?v=0rws5efYalk
  title: Chamath Just Made BILLIONS!!!
---

# Overview

David Carbutt covers Nvidia's licensing deal with Groq — valuing Chamath Palihapitiya's roughly decade-long bet at around $20 billion — and argues the win came from backing a proven, non-consensus founder rather than chasing obvious winners. Groq founder Jonathan Ross, possibly the only high-school dropout to start a billion-dollar company, built Google's TPU as a slush-fund side project after Jeff Dean's famous two-slide 2012 presentation ("good news, machine learning works; bad news, we can't afford it" — deploying speech recognition alone would have needed $20-40 billion of new data centers). Ross's team beat two rival internal projects, one led by a Turing Award winner, using a systolic array he reinvented without knowing the term — and that architecture now underpins Google's deca-billion-dollar cloud business, Meta's TPU talks, Anthropic's reservation of up to a million TPUs, and even OpenAI's use of Google Cloud.[^chamath-just-made-billions-0rws5efYalk]

The technical heart of the video is Chamath's prefill/decode framing: prefill (reading the prompt) is compute-bound, where Nvidia's parallel GPUs dominate; decode (generating tokens one at a time) is memory-bandwidth-constrained, and Groq deliberately built for it from day one with conservative process technology and on-chip SRAM rather than fighting Nvidia on its own turf. A Saturday call between Jensen Huang and Chamath turned an engineering experiment into the deal. Carbutt closes with Ross's provocations: doubling Anthropic's or OpenAI's inference compute would nearly double their revenue within a month, AI will cause labor shortages rather than mass unemployment via deflation, opting out of work, and new industries, and Nvidia's $100 billion OpenAI investment isn't an "infinite money loop" because at least ~40% of the spend flows out to suppliers.[^chamath-just-made-billions-0rws5efYalk]

# Key points

- Nvidia entered a licensing agreement for Groq's inference-chip technology in a deal around $20 billion — a "victory lap" for Chamath, who backed and repeatedly rescued Groq for close to a decade, investing 5-6 years before ChatGPT existed.[^chamath-just-made-billions-0rws5efYalk]
- Jonathan Ross started Google's TPU in 2012 as a side project funded from a VP's "slush fund," competing against two other internal accelerator teams, one led by a Turing Award winner, and won with a systolic-array design he didn't know had a name.[^chamath-just-made-billions-0rws5efYalk]
- Jeff Dean's two-slide pitch: Google's speech model beat humans but deploying it would require doubling or tripling Google's data-center footprint — 20-40 data centers at ~$1B each, $20-40B, for speech recognition alone.[^chamath-just-made-billions-0rws5efYalk]
- The TPU now powers a deca-billion-dollar-a-year Google Cloud business with 10,000-chip pods; the architecture beats GPUs by 50-100% per dollar on specific workloads; Meta is in talks to buy billions in TPUs, Anthropic reserved up to a million, and OpenAI announced it will use Google Cloud.[^chamath-just-made-billions-0rws5efYalk]
- Google is spending $85 billion on infrastructure this year — called the largest single-year tech investment in history — with about two-thirds going to chips, TPUs, and data centers.[^chamath-just-made-billions-0rws5efYalk]
- Prefill vs decode: prefill is compute-bound and Nvidia "crushes" it; decode is memory-bandwidth-constrained, and Groq's day-one choices — conservative process node, heavy on-chip SRAM — made it as good or better than anyone at decode.[^chamath-just-made-billions-0rws5efYalk]
- Chamath's strategic logic: trying to copy the Nvidia/Google stack would fail ("they're too smart, too capitalized, too good"), so Groq took a different architecture aimed at where the bottleneck would be 5-10 years out.[^chamath-just-made-billions-0rws5efYalk]
- Deal origin: after Nvidia's May announcement letting its chips talk to other hardware, Groq engineers experimented over the summer; Jensen Huang told Chamath on a Saturday call "I think this thing is really real," and Nvidia acted decisively.[^chamath-just-made-billions-0rws5efYalk]
- Chamath compares outcomes — Slack sold to Salesforce for $25B versus Groq at $20B — but says Groq is a foundational layer, not a point product, that Nvidia can use to make AI cheaper and more accessible.[^chamath-just-made-billions-0rws5efYalk]
- Jonathan Ross claims OpenAI and Anthropic are compute-limited: given double the inference compute, their revenue would almost double within a month (Anthropic's rate limits, OpenAI throttling chat speed).[^chamath-just-made-billions-0rws5efYalk]
- Ross's macro view: AI brings massive deflationary pressure, people opting out of the economy (working fewer hours and retiring earlier), and unimaginable new jobs — he predicts labor shortages, not mass unemployment, citing agriculture's fall from 98% to 2% of the US workforce.[^chamath-just-made-billions-0rws5efYalk]
- On hyperscaler capex, Ross says the Mag 7 spend "like drunken sailors" to keep leadership, and rejects the Nvidia-OpenAI round-tripping charge: it's not an infinite loop because at least ~40% of dollars go out to suppliers building real infrastructure.[^chamath-just-made-billions-0rws5efYalk]

# Takeaways

Carbutt's conclusion is that the Groq windfall validates a specific investing playbook: back founders who have already built something nobody else could — Ross had built the architecture Google, Meta, Anthropic, and OpenAI all now depend on — and target the bottleneck that will matter in five to ten years rather than the benchmark everyone competes on today. Groq built for the decode/inference constraint when AI chips weren't even a funded category, and Carbutt presents Ross's compute-limited thesis and labor-shortage prediction as must-watch context for where the AI economy goes next.[^chamath-just-made-billions-0rws5efYalk]

[^chamath-just-made-billions-0rws5efYalk]: "Chamath Just Made BILLIONS!!!", David Carbutt, YouTube, 2026-01-05 [Mirrored transcript](/references/chamath-just-made-billions-0rws5efYalk.md)

# Related topics

- [NVIDIA CEO: A 1,000,000X is Coming.](/topics/nvidia-ceo-a-1-000-000x-is-coming-5W1k6kaVpiY.md) — same-series continuation — Groq quasi-acquisition deep dive one week later
- [NVIDIA CEO Leaves CNBC Speechless](/topics/nvidia-ceo-leaves-cnbc-speechless-zdocj0mx2-I.md) — outcome — Groq deal lands on ~25% of Vera Rubin workloads
- [Chamath on Tesla: Nobody's Ready For What Elon’s Building](/topics/chamath-on-tesla-nobody-s-ready-for-what-elons-b-QUYOO04hxWA.md) — shared-mechanism — Groq deal exemplifies Chamath's IP-licensing-replaces-M&A thesis
- [Gene Munster: Nobody's Ready for what’ NVIDIA’s Building](/topics/gene-munster-nobody-s-ready-for-what-nvidias-bui-VwagAcnl6BI.md) — same-series — the Groq deal origin behind Munster's tiered-token GTC takeaway
