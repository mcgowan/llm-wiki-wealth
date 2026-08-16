---
type: Topic
title: We've Never Seen an AI Like This (Claude Fable 5)
description: Deep dive on Anthropic's Claude Fable 5 launch — a two-version frontier model
  where the public Fable 5 is heavily safeguarded while the unrestricted Mythos 5 stays
  with vetted partners — covering demos (Library of Babel, Yosemite recreation, live
  customer-call product building), benchmark blowouts, and the debate over restricted
  access to frontier intelligence.
tags:
- anthropic
- claude-fable-5
- claude-mythos
- ai-safeguards
- ai-benchmarks
- recursive-self-improvement
status: stable
published_at: '2026-06-10T16:24:55+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-15T17:25:57Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-15T17:29:53Z'
sources:
- id: we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U
  resource: https://www.youtube.com/watch?v=5VOgRuDWK_U
  title: We've Never Seen an AI Like This (Claude Fable 5)
---

# Overview

Days after Anthropic publicly asked rival labs to slow down AI research, it released what the hosts call the most powerful model the world has ever seen — with a twist. It's one model in two versions: Claude Fable 5, a class above Opus and available to everyone but heavily safeguarded (it refuses anything touching biology, chemistry, cybersecurity, or model distillation, rerouting such queries to Opus 4.8), and Claude Mythos 5, the unrestricted version, gated to vetted partners because of its bioweapons and cyber capabilities. The hosts frame this as a historic fork in the road: for the first time in software history, paying customers can't buy the same level of access institutions get — the new metric isn't how smart your model is, but the gap between the model you get and the one others get.[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]

The episode showcases what makes Fable different — one-prompt creations like Dan Shipper's infinite 3D Library of Babel, a browser-runnable 1:1 Yosemite recreation built from satellite and topographic data, and a salesperson whose Claude built requested features live during a customer call — plus benchmark results that leave GPT 5.5, Gemini 3.1 Pro, and Opus 4.8 far behind. The hosts also test its visual-spatial reasoning themselves, converting a hand-drawn floor plan into an architecturally accurate SVG that then route-planned a sofa delivery. They close on the tension: the safeguards are overaggressive for legitimate users (it wouldn't even explain mitochondria), the model is temporarily free only through June 22 due to compute constraints, and Anthropic's use of Mythos to build Fable suggests recursive self-improvement is nearly here.[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]

# Key points

- Claude Fable 5 (public, safeguarded) and Claude Mythos 5 (unrestricted, vetted-partners-only) are two versions of one model; Mythos poses bioweapon and cybersecurity risks beyond its Mythos preview predecessor and works with cleared partners under Project Glasswing, reportedly accelerating some bio experiments by a full order of magnitude.[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]
- Fable 5 blocks four categories — cybersecurity, biology, chemistry, and distillation — via an AI safety classifier that reroutes triggered queries to Opus 4.8; distillation-flagged requests get intentionally degraded performance without notice (officially in 0.3% of cases).[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]
- The hosts find the safeguards overdone: asking "how does mitochondria work" or summarizing biology papers gets rerouted, locking well-intentioned users out of frontier intelligence in whole disciplines.[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]
- Demo highlights: Dan Shipper recreated the infinite Library of Babel as high-fidelity 3D from one prompt in under an hour (including his own essays); another prompt produced a browser-runnable 1:1 Yosemite replica by autonomously pulling satellite imagery and topographic maps.[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]
- Ethan Mollick rebuilt Snake with sound and power-ups that are literal software patches — miss one and a live coding error (a wormhole) enters the game; Fable also played Pokemon Fire Red to completion in about 50 minutes via screenshots and button decisions, and played Factorio well.[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]
- Todd Saunders had Claude transcribe a customer call and build the features customers wished for in real time, demoing a working product with the exact workflow 15 minutes after they described it.[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]
- Enterprise: Stripe migrated 50 million lines of Ruby — normally ~2 months for several engineering teams — in less than a day using two to three Fable instances.[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]
- Benchmarks: on Frontier Code, Fable 5 low mode scores over 10% versus GPT 5.5 extra-high's 5.7%; on SWE Pro it scores 22 points above GPT 5.5, pulling away from Gemini 3.1 Pro and Opus 4.8; on GDPval (real-world knowledge-worker tasks) Mythos 5 nearly saturates the benchmark, with its output preferred over human experts' more than 50% of the time.[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]
- The hosts' own demo: Fable converted a clunky hand-drawn floor plan into a clean, architecturally accurate SVG with square-meter areas and door swing angles, then physically route-planned whether a specific sofa could be maneuvered in (verdict: yes, but pivoted on its side, with two viable routes).[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]
- Anthropic publicly said Mythos preview was used to build Fable 5 — evidence, the hosts argue, that recursive self-improvement is "almost achieved" and Anthropic may be breaking away as release cadence accelerates (Opus 4.8 was under ~30 days earlier).[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]
- Access economics: Fable 5 is included free on Pro/Max/Team/enterprise plans only through June 22, then moves to usage credits as capacity allows; it burns usage twice as fast as Opus; API pricing is $10/M input and $50/M output tokens versus GPT 5.5's $5/$30.[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]
- The model is engineered for 6-12 hour long-horizon autonomous work with a loop function that solves problems without asking — enabling one-prompt world engines and games.[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]

# Takeaways

The hosts declare "a new era": the frontier has jumped further than at any point in recent memory, OpenAI must now answer, and Anthropic appears to be running away with it. But the launch crystallizes the governance question they think will define the coming years — who gets access to the most capable model, and who decides? They theorize future restricted verticals (imagine a trading model gated to Citadel but not Jane Street) and note talk of government stakes in AI labs, concluding alignment and safety debates are no longer abstract now that models are this capable. On balance they side with Anthropic's caution — better to have a restricted Fable than no Fable — while urging that the overaggressive V1 safeguards loosen over time, and encouraging listeners to try the model on projects they've been putting off, since one detailed prompt now suffices.[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]

[^we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U]: "We've Never Seen an AI Like This (Claude Fable 5)", Limitless Podcast, YouTube, 2026-06-10 [Mirrored transcript](/references/we-ve-never-seen-an-ai-like-this-claude-fable-5-5VOgRuDWK_U.md)

# Related topics

- [Not Using Opus 5 Will Cost You (A Lot)](/topics/not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk.md) — shared-mechanism — Opus 5 as workhorse tier under the gated Fable/Mythos
- [Anthropic's Claude Mythos Just Broke Containment (Full Story)](/topics/anthropic-s-claude-mythos-just-broke-containment-AAm_VuXDoVw.md) — same-series continuation — Mythos strategy formalized as Fable/Mythos 5 two-tier launch
- [AI Will Never Be The Same After This](/topics/ai-will-never-be-the-same-after-this-vHFIvXE7hcg.md) — same-series continuation — the Fable 5 launch this ban order pulls back
- [How to Take Advantage of Claude's Comeback (Do This Now!)](/topics/how-to-take-advantage-of-claude-s-comeback-do-th-KCSLmqnq-II.md) — outcome — Fable 5 returns from ban with new safeguards
- [OpenAI Panicking as Anthropic Crushes Every Record](/topics/openai-panicking-as-anthropic-crushes-every-reco-gIIC7BcwkeE.md) — outcome — Anthropic's record run peaks with the Fable 5 launch
- [Anthropic Accidentally Leaked Claude Mythos (Everything We Know)](/topics/anthropic-accidentally-leaked-claude-mythos-ever-rqerCvdCLks.md) — outcome — Capybara-tier secret model debuts publicly as Fable 5 / Mythos 5
- [Claude Opus 4.7 Is Out... But Anthropic Is Hiding Something](/topics/claude-opus-4-7-is-out-but-anthropic-is-hiding-s-MBLukIyllgU.md) — outcome — hidden-model strategy formalized as public Fable, gated Mythos 5
