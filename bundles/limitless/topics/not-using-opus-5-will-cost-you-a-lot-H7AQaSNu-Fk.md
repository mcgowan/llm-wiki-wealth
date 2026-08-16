---
type: Topic
title: Not Using Opus 5 Will Cost You (A Lot)
description: A hands-on review of Anthropic's Claude Opus 5 — the workhorse model
  under Fable 5 that one-shots AAA-quality games, scores a record 30% on ARC-AGI-3
  via algebraic scene notation, costs half of Fable, and triggers far fewer safety
  stops — plus sub-agent prompting techniques to get the most from it.
tags:
- anthropic
- claude-opus-5
- ai-agents
- arc-agi
- ai-model-safety
- prompting
status: stable
published_at: '2026-07-28T14:42:18+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-15T17:25:57Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-15T18:24:00Z'
sources:
- id: not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk
  resource: https://www.youtube.com/watch?v=H7AQaSNu-Fk
  title: Not Using Opus 5 Will Cost You (A Lot)
---

# Overview

The hosts spend the episode hands-on with Claude Opus 5, Anthropic's iteration after Opus 4.8 that sits just under Claude Fable 5 — a model that is "not the best, not the smartest, not the cheapest or fastest" yet has become their favorite release of the year. The case rests on demos: a one-shot, 1.5-hour, ~150,000-token prompt that produced a structurally accurate, playable 3D rendering of the Brooklyn Bridge at sunset; Matt Shumer's one-shot Call of Duty-grade FPS the hosts play live in-browser; and an SSX Tricky-style snowboarding game that a quoted commentator (Signal) estimates would have grossed $5-10M in the 2012 App Store. The connective lesson is prompting technique: fan out sub-agents on components, add a harsh-critic manager agent, and loop until visually AAA — a pattern applicable to any work task, not just games.[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]

Beyond demos, the hosts frame Opus 5 as the value play in Anthropic's "5-class" family (Mythos 5, Fable 5, Sonnet 5): it scored 30% on ARC-AGI-3 versus the previous 7.8% high from GPT 5.6 Sol Max — by converting visual layouts into algebraic notation and reasoning on the math — at half Fable's cost ($5/M input, $25/M output tokens), and it hits safety stops about 85% less often than Fable 5, whose government-mandated safeguards frequently relegate queries to older models. They position it as Anthropic's aligned answer to Chinese open-source rivals like Moonshot's Kimi K3, whose weights were opening the day of recording: near-frontier capability, but hardened against prompt injection and misuse.[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]

# Key points

- Claude Opus 5 follows Opus 4.8, sits just under Claude Fable 5, and is priced the same as 4.8 — about $5 per million input tokens and $25 per million output, 50% cheaper than Fable 5.[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]
- Demo one: a single prompt ran ~1.5 hours and ~150,000 tokens to build a dimensionally accurate, game-quality rendered Brooklyn Bridge with sunset lighting, moving trucks, swaying deck, and camera shots — with Opus spawning sub-agents that screenshot and self-review until satisfied.[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]
- Matt Shumer's one-shot FPS prompt produced a playable, Call of Duty-like browser game with textures, skybox, footstep audio, and hit sounds; his prompt pattern — fan out sub-agents per component, loop each, and have a separate harsh-critic sub-agent verify AAA quality — is the episode's key reusable technique.[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]
- A one-shot snowboarding game rivaling SSX Tricky prompted Signal's observation that a game worth $5-10M in the 2012 App Store can now be one-shotted by roughly anyone — "$10 million of economic value wiped out in 15 years on only one game."[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]
- Opus 5 scored 30% on ARC-AGI-3 versus the prior high of 7.8% by GPT 5.6 Sol Max; ARC reported a previously unseen capability — converting puzzle layouts into algebraic notation and reasoning over the math instead of the visuals.[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]
- Anthropic notably did not advertise the ARC-AGI-3 record — the hosts speculate the lab is downplaying intelligence claims for fear of regulation, after the US government forced extra safeguards on Fable 5 and blocked a public Mythos release.[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]
- Safety behavior is the big usability win: ~85% fewer stops/relegations than Fable 5, which frequently trips safety flags on innocent bio or cybersecurity questions; Opus 5 answers those while resisting prompt injection — it will scan your computer for bugs but won't write an exploit fix directly.[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]
- Usage guidance: Opus 5 is a workhorse for shorter tasks — one host prefers "medium" thinking effort because long-duration reasoning can get tripped up, describing it as "the little brother trained by Fable" that inherits verbose "Fable speak"; Fable 5 remains better for extreme reasoning and top-level coding.[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]
- Access: the free plan and the $20/month plan include substantial Opus 5 usage, while Fable 5 requires the ~$100 max plan; Anthropic is also giving many accounts $100 in usage tokens — though Opus 5 is a "token guzzler" offset by a higher allowance.[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]
- Anthropic has shipped four frontier models in eight weeks (Mythos 5, Fable 5, Sonnet 5, Opus 5), roughly one every other week, with Opus 5 completing the family as the fallback when Fable's safeguards trigger.[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]
- Context: Moonshot Labs' Kimi K3 offers near-frontier capability cheaply with weights opening that day but no safeguards; Nvidia and Microsoft signed an open-source waiver that weekend while Anthropic abstained.[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]

# Takeaways

Both hosts have made Opus 5 their new default daily model: it delivers most of Fable 5's capability at half the cost with dramatically fewer safety interruptions, making it "arguably the perfect version of Fable 5" for general use and, in one host's view, the model to choose over GPT 5.6 Sol as an everyday driver. Their advice: reserve Fable 5 (or Mythos 5, for classified partners) for the hardest reasoning and best-in-class coding, run Opus 5 on medium thinking effort for cleaner outputs, and exploit its native multi-agent fan-out — the "hundred employee workers" pattern — as the future of how work gets executed. They also read Opus 5 as proof that a safety-hardened frontier model can compete with unguarded open-source alternatives on usability rather than restriction.[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]

[^not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk]: "Not Using Opus 5 Will Cost You (A Lot)", Limitless Podcast, YouTube, 2026-07-28 [Mirrored transcript](/references/not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk.md)

# Related topics

- [Why We Switched from Claude Code to OpenAI Codex](/topics/why-we-switched-from-claude-code-to-openai-codex-BE_oJD5n-6k.md) — counterpoint — Opus 5 makes the case for switching back to Claude
- [Claude Opus 4.7 Is Out... But Anthropic Is Hiding Something](/topics/claude-opus-4-7-is-out-but-anthropic-is-hiding-s-MBLukIyllgU.md) — same-series continuation — Claude Opus release line from 4.7 to 5
- [We've Never Seen an AI Like This (Claude Fable 5)](/topics/we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U.md) — shared-mechanism — Opus 5 as workhorse tier under the gated Fable/Mythos
- [How to Take Advantage of Claude's Comeback (Do This Now!)](/topics/how-to-take-advantage-of-claude-s-comeback-do-th-KCSLmqnq-II.md) — same-series continuation — comeback extends with workhorse Opus 5 tier
- [This is the Only Way to Use AI](/topics/this-is-the-only-way-to-use-ai-JZ2snILxAu0.md) — follow-up — sub-agent prompting puts the loops ladder into practice
- [You Don't Need the Smartest AI Anymore](/topics/you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs.md) — outcome — workhorse-under-frontier split arrives as Opus 5 under Fable
