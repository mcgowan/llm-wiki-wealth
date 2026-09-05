---
type: Topic
title: Anthropic & Amazon Make Bet of a LIFETIME
description: "Anthropic hired the founder of Google's custom-chip program, mirroring Amazon's decade-long bet on in-house silicon (Graviton, Trainium) — David Carbutt lays out why AI labs eventually stop renting chips, and the five reasons this bet could still fail."
tags:
- anthropic
- amazon
- custom-silicon
- nvidia
- ai-infrastructure
- semiconductors
status: stable
published_at: '2026-08-28T12:52:51+00:00'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-30T02:35:00Z'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-30T02:18:54Z'
sources:
- id: anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50
  resource: https://www.youtube.com/watch?v=1jznywdY-50
  title: Anthropic & Amazon Make Bet of a LIFETIME
---

# Overview

David Carbutt frames Anthropic's newest hire as a repeat of Amazon's decade-old bet on custom silicon. On 21 August, Bloomberg reported Anthropic hired Amir Salek — founder of Google's custom-chip program (2013-2022) and, before that, founder of Nvidia's system-on-chip design group — into its compute team. Salek's hire came 16 days after Anthropic confirmed it was building an in-house chip team, and follows a June hire of Clive Chan, OpenAI's former hardware lead, as evidence of a deliberate build-out rather than a hedge.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]

Carbutt lists Anthropic's existing compute deals — Google/Broadcom TPUs, up to 5GW from Amazon (Graviton + Trainium 2, plus a $100B+/10-year cloud commitment), up to 2GW of AMD Instinct accelerators, Nvidia hardware via CoreWeave, all of SpaceX's Colossus 1, and a ~$250M first order with UK startup Fractal — to make the point that Anthropic owns none of the chip designs it runs on, and several of its suppliers (Google, Amazon, SpaceX) are also rivals selling competing AI products or renting Anthropic the very capacity it depends on.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50] Three reasons justify building your own chip, per Carbutt: cost-per-token (a general-purpose chip wastes capacity a model-specific chip wouldn't, and margins compound at Anthropic's scale), supply priority (advanced chips and memory are scarce, and owning design moves you up the queue — reinforced by Anthropic's May 2025 partnerships with Samsung, SK Hynix, and Micron and a June memory-supply deal with Micron), and independence from Nvidia's 75-80% AI-accelerator market share and pricing power.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]

The Amazon parallel: Amazon began Graviton and Inferentia/Trainium years before any AI boom justified it, absorbing years of doubt before AWS's custom-silicon and AI businesses each passed $25B in annual run rate, growing at triple-digit rates, against a ~$496B AWS order backlog. Carbutt argues Anthropic faces the same logic on a faster timeline — its run rate went from ~$9B to ~$60-70B in months — but lacks Amazon's decade of runway.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50] He lists five risks: chip design takes years, not quarters (Google took 8.5 years under Salek; Amazon started in 2015); designing a leading-edge chip costs hundreds of millions even before factory/memory capacity is secured (though Anthropic's first adjusted operating income and $65B raise at a ~$1T valuation suggest money isn't the constraint — time is); Nvidia's CUDA software moat is arguably as important as the silicon itself; Google (a chip-design rival and an Anthropic capacity supplier, and 14%-plus owner of Anthropic) creates an awkward conflict since Salek knows Google's roadmap intimately; and none of this solves Anthropic's near-term capacity crunch, since a custom chip is a multi-year bet that doesn't change this quarter's shortage.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]

# Key points

- Bloomberg (21 Aug): Anthropic hired Amir Salek, founder of Google's custom-chip program (2013-Feb 2022) and earlier founder of Nvidia's SoC design group, into its compute team under CCO-reporting compute head James Bradbury.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]
- Salek's hire came 16 days after Anthropic confirmed an in-house chip team, and follows the June hire of ex-OpenAI hardware lead Clive Chan — a pattern Carbutt reads as deliberate, not a hedge.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]
- Anthropic's compute supplier list: Google/Broadcom TPUs (next-gen from 2027), up to 5GW from Amazon (Graviton + Trainium 2/3/4, $100B+ over 10 years), up to 2GW AMD Instinct accelerators (signed July), Nvidia via CoreWeave, all of SpaceX's Colossus 1, and a ~$250M first order with UK chip startup Fractal.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]
- Several of those suppliers are also rivals: Google runs Gemini, Amazon has its own models, and SpaceX is Anthropic's landlord at Colossus 1 while shipping competing agent products.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]
- Amazon's Trainium 2 chips are ~30% better value than comparable GPUs per Amazon; Nvidia holds 75-80% of the AI accelerator market with ~75% margins.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]
- Anthropic partnered with Samsung, SK Hynix, and Micron (May 2025) as both investors and suppliers, and signed a multi-year memory-supply and co-design deal with Micron (June).[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]
- Amazon's AI and chip businesses each exceed $25B in annual run rate, growing triple-digit%, against a ~$496B AWS order backlog (Andy Jassy: AWS could become a $1T business).[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]
- Anthropic's run rate grew from ~$9B to ~$47B in months, now reported near $60-70B; it posted its first adjusted operating income and closed a $65B round (May) at a ~$1T valuation.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]
- Anthropic already runs ~500,000 Trainium 2 chips at "Project Rainier," one of the largest compute clusters in the world — evidence the Amazon relationship is already load-bearing.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]
- Five risks Carbutt flags: multi-year design timelines; hundreds of millions in upfront cost before factory/memory capacity; Nvidia's CUDA software moat; Google's dual role as supplier/rival/14%+ shareholder; and no near-term fix for current capacity constraints.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]
- Carbutt's watch signal: continued senior hiring from Google/Nvidia/Amazon signals commitment; hiring stopping after Salek would suggest the move was just a hedge.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]

# Takeaways

Carbutt reads the Salek hire as Anthropic replaying Amazon's decade-long custom-silicon playbook on a compressed timeline, driven by the same logic every large AI buyer eventually hits: renting chips designed for someone else's workload caps margin and puts you at the back of a supply queue you don't control. He treats Amazon's Trainium build-out — years of unclear payoff before AWS's silicon and AI units each passed $25B in run rate — as the proof case, and frames Anthropic's move as buying not a chip but "the right to stop asking permission for other people's chips." The open question he leaves unresolved is whether continued senior hiring follows Salek, which he treats as the tell for whether this is a serious multi-year commitment or a hedge.[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]

[^anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50]: "Anthropic & Amazon Make Bet of a LIFETIME", David Carbutt, YouTube, 2026-08-28 [Mirrored transcript](/references/anthropic-amazon-make-bet-of-a-lifetime-1jznywdY-50.md)

# Related topics

- [A Once in a Lifetime Opportunity is Coming](/topics/a-once-in-a-lifetime-opportunity-is-coming-_0XAJUI33VQ.md) — same-series, Anthropic infrastructure thread — custom-silicon ambition here paired with the memory-bottleneck and compute-leasing argument there
- [What Michael Burry's Bet Proves About Palantir](/topics/what-michael-burry-s-bet-proves-about-palantir-1qrsR07YTcU.md) — shared entity, contrasting angle — Anthropic's infrastructure ambition here versus its enterprise-market friction (the Pentagon ban) there
- [Nvidia's $4.5T Monopoly: Why Nobody Can Leave](/topics/nvidia-s-4-5t-monopoly-why-nobody-can-leave-ifk8HzXe4B4.md) — counterpoint — this custom-silicon bet is exactly the mechanism by which a hyperscaler customer tries to escape the lock-in that topic argues is unbreakable
- [Wall Street Makes The Biggest Bet in American History](/topics/wall-street-makes-the-biggest-bet-in-american-hi-RNyx2zZiObE.md) — same-series continuation — the Anthropic infrastructure-financing thread continues from a custom-silicon hire into a $35B off-balance-sheet TPU SPV
