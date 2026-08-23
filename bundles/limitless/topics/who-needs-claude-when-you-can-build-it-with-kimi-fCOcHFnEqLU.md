---
type: Topic
title: Who Needs Claude When You Can Build It With Kimi K2.5?
description: The hosts test Moonshot's open-source Kimi K2.5 — a natively multimodal
  Chinese model that clones websites from screen recordings, swarms up to 100 sub-agents
  with 1,500 tools, and undercuts Claude Opus 4.5 by ~90% on token cost — as a free
  alternative to expensive Claude agent workflows.
tags:
- kimi-k2-5
- moonshot-ai
- open-source-models
- ai-agents
- china-ai
- anthropic
status: stable
published_at: '2026-01-29T11:01:12+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-15T17:25:57Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-15T18:36:00Z'
sources:
- id: who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU
  resource: https://www.youtube.com/watch?v=fCOcHFnEqLU
  title: Who Needs Claude When You Can Build It With Kimi K2.5?
---

# Overview

Framed as an antidote to agent workflows like Claude Co-work and Claude Bot that can burn hundreds of dollars in an afternoon, this episode showcases Kimi K2.5, Moonshot Labs' fully open-source, open-weight Chinese model — dubbed "the Anthropic of China" — which hit number one trending on HuggingFace within hours of an unannounced release. The signature demo: one host fed it a screen recording of Anthropic's website and, in ~25 minutes with a single prompt, got back a pixel-faithful, published replica — the model's video-to-understanding-to-code pipeline being one of three breakthroughs the hosts highlight, alongside native multimodality (15 trillion tokens of mixed text, audio, and visual training data) and an agent swarm that spins up to 100 parallel sub-agents with access to over 1,500 tools, cutting task time by ~4.5x via a novel "parallel agent reinforcement learning" technique that avoids agent collapse.[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]

The economics carry the argument: a rumored (and skeptically caveated) $4.6M training cost, a 50.2% score on Humanity's Last Exam beating Claude Opus 4.5 and GPT 5.2, and API pricing of $0.60/$3 per million tokens versus Opus 4.5's $5/$25 — roughly a 90% discount, which the hosts attribute to software innovation plus a deliberate market-share strategy of destroying Western labs' inference margins. They discuss Moonshot's 31-year-old Tsinghua/Carnegie Mellon-trained founder (ex-Google Brain, Meta AI), demos ranging from a Friends-apartment blueprint-to-3D conversion to full film-script agent swarms, and the strategic point that open weights can't be revoked the way Anthropic cut xAI off from Claude Code.[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]

# Key points

- Kimi K2.5 from Moonshot Labs is fully open source and open weight; released quietly with no publicity, it became HuggingFace's number one trending model within hours.[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]
- Headline demo: a screen recording of Anthropic's website fed to the model produced an exact working replica in ~25 minutes from one prompt; a second website clone took ~7.5 minutes — video-to-code, analyzing every frame and pixel, versus the image-to-code most models manage.[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]
- Trained on ~15 trillion tokens mixing text, audio, and visual data — natively multimodal, shifting interaction from describing what you want to showing it.[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]
- Agent swarm: up to 100 parallel sub-agents (researcher, fact-checker, web developer, physics/life-science experts) coordinated by an "orchestrator" brain, each with access to 1,500+ tools, cutting execution time ~4.5x — e.g. a complete film short with script, shot list, and rendered frames in minutes.[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]
- Moonshot pioneered a parallel-agent reinforcement-learning training technique (published as a paper) that prevents "agent collapse" — models reverting to sequential execution — at 100 concurrent agents.[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]
- Rumored training cost is $4.6M — which the hosts caveat heavily, noting Chinese labs are "notorious for lying" about training costs — versus billions spent by OpenAI.[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]
- Benchmarks: 50.2% on Humanity's Last Exam, beating Claude Opus 4.5 and GPT 5.2, though it does not beat Anthropic at coding; on general agentic tasks the hosts call it slightly more capable than Opus 4.5 at one-tenth the cost.[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]
- Pricing: $0.60 per million input tokens and $3 per million output versus Opus 4.5's $5/$25 (itself down from $15/$75 at launch) — ~90% cheaper; Kimi also grants three free agentic tasks per week.[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]
- The hosts read the pricing as strategy: Moonshot doesn't need profit, it wants market share and to compress Anthropic's inference margins (Anthropic made ~$10B revenue last year, much of it margin on inference).[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]
- Open weights are un-revokable: Anthropic cut xAI's access to Claude Code weeks earlier, something impossible with an open model — a lock-in hedge for developers running agent stacks like Claude Bot at one-tenth the cost.[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]
- Moonshot's founder is 31, Tsinghua-educated (the top feeder of AI researchers; 50% of the world's top AI researchers reside in China), with a sub-four-year Carnegie Mellon PhD and stints at Google Brain and Meta AI research.[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]
- Context cited: Anthropic staff report 80-100% of production code is written by Claude Code, and Dario Amodei published a cautionary essay the hosts describe as a bearish AGI-era warning; OpenAI's Codex upgrade is expected within weeks.[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]

# Takeaways

The hosts conclude the clear winner is the user: frontier-adjacent capability is now free or nearly free, and creative friends priced out of a $200/month Claude Code Max plan can build websites today with one prompt. The Anthropic-loyal host maintains Kimi K2.5 isn't as good as Claude Code overall but concedes it's "scarily good" at front-end and agentic work, and both see China and open source converging into a genuine moment that pressures Western labs' margins. They predict the closed labs' current silence precedes a boom — new frontier models within weeks that will make K2.5 "look like child's play" — while acknowledging the deeper unease that AI now largely builds itself.[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]

[^who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU]: "Who Needs Claude When You Can Build It With Kimi K2.5?", Limitless Podcast, YouTube, 2026-01-29 [Mirrored transcript](/references/who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU.md)

# Related topics

- [Qwen AI Just Showed Why The US Can't Ignore China Anymore](/topics/qwen-ai-just-showed-why-the-us-can-t-ignore-chin-W1Mws_qxCRU.md) — same-series continuation — earlier chapter of China's frontier catch-up arc
- [Kimi K3 Just Changed Everything...](/topics/kimi-k3-just-changed-everything-xnlhY-faZ8c.md) — same-series continuation — Moonshot's Kimi arc from K2.5 cost-cutter to frontier
- [China Just Built a Claude Mythos You Can Download (GLM 5.2)](/topics/china-just-built-a-claude-mythos-you-can-downloa-uxtjkT6bZqU.md) — same-series continuation — China open-source arc from Kimi K2.5 onward
- [You Don't Need the Smartest AI Anymore](/topics/you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs.md) — same-series continuation — cheap-model-over-frontier thesis started with Kimi K2.5
- [America's AI Lead Just Disappeared (Kimi K3)](/topics/america-s-ai-lead-just-disappeared-kimi-k3-n7nMmUlACkQ.md) — same-series continuation — Moonshot's Kimi arc from K2.5 to frontier K3
- [There's Only One Right Answer](/topics/there-s-only-one-right-answer-tBe0F4wZQ4o.md) — shared-mechanism, local/open-weight models angle
