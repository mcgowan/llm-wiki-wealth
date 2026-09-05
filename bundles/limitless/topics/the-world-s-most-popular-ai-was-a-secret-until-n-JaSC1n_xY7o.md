---
type: Topic
title: The World's Most Popular AI Was a Secret... Until Now
description: A stealth model called "Ox Alpha" gave away 100 trillion tokens of free inference
  on OpenRouter, dethroning DeepSeek as the platform's most-used model, before being traced to
  Z.AI (Zhipu/GLM) — reigniting debate over Chinese continual-learning claims, state-subsidized
  free inference, and whether frontier-brand intelligence still matters to users.
tags:
- china
- open-source-ai
- zhipu-glm
- openrouter
- inference-economics
status: stable
published_at: '2026-08-27T14:45:04+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-30T02:18:06Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-30T02:45:00Z'
sources:
- id: the-world-s-most-popular-ai-was-a-secret-until-n-JaSC1n_xY7o
  resource: https://www.youtube.com/watch?v=JaSC1n_xY7o
  title: The World's Most Popular AI Was a Secret... Until Now
---

# Overview

A stealth model codenamed "Ox Alpha" launched on OpenRouter on August 20 offering ~100 trillion tokens of free usage (an estimated $20–30M/day in inference cost at frontier pricing), a 1-million-token context window, and multimodal (text/image) support — within days it became OpenRouter's most-used model ever, more than double the usage of the previous leader, DeepSeek's Flash.[^the-world-s-most-popular-ai-was-a-secret-until-n-JaSC1n_xY7o] On the Deep SWE coding benchmark it initially scored 80% (versus Fable 5's 65% and GLM 5.3's 62%), though real-world usage settled closer to 63%. Clues — an identical tokenizer to GLM, evasive answers to politically sensitive prompts (e.g., Taiwan) matching known Chinese-model behavior, and Google DeepMind employees' social posts — pointed to Z.AI/Zhipu, confirmed via Bloomberg reporting the same week the hosts recorded. The hosts conclude it is most likely a smaller "flash" distillation (~2–3 trillion parameters) of Zhipu's larger GLM line rather than a genuinely new frontier model, built to serve very cheap, fast inference (rumored 30–50 cents per million tokens) ahead of a planned open-weighting.[^the-world-s-most-popular-ai-was-a-secret-until-n-JaSC1n_xY7o]

# Key points

- Users noticed outputs appeared to improve day-over-day, fueling speculation the model has "continual learning" (retaining and building on what it learns from user sessions rather than resetting each time) — the hosts are skeptical, favoring a simpler explanation of iterative checkpoint releases, but flag that if China had achieved real continual learning it would meaningfully close the gap with US frontier labs, since it would let smaller, cheaper models compound intelligence over time rather than needing to be retrained at massive expense.[^the-world-s-most-popular-ai-was-a-secret-until-n-JaSC1n_xY7o]
- Elon Musk had predicted Chinese/open-source models wouldn't reach "mythos-level" cybersecurity-risk capability until Q1 2027; Zhipu's founder publicly countered it would take two to three months — a prediction Ox Alpha's emergence roughly bore out.[^the-world-s-most-popular-ai-was-a-secret-until-n-JaSC1n_xY7o]
- The hosts read the giveaway as likely state-subsidized: Zhipu reportedly earned ~$100M in revenue against a net loss ~7x that, and trades at ~750x revenue, a business profile the hosts say cannot organically sustain giving away tens of millions of dollars of daily inference — consistent with a broader Chinese strategy (also seen with DeepSeek) of flooding the market with cheap intelligence to cap what Anthropic and OpenAI can charge.[^the-world-s-most-popular-ai-was-a-secret-until-n-JaSC1n_xY7o]
- OpenRouter's stealth-model provider (Zhipu) stated it retains prompts and responses but claims not to use them for training — a claim the hosts explicitly do not trust, and they warn users against feeding proprietary code or sensitive data into the free model given the scale of context-window data being collected (up to 1M tokens per session).[^the-world-s-most-popular-ai-was-a-secret-until-n-JaSC1n_xY7o]
- The hosts frame the episode as a real-world "Pepsi challenge": with brand identity hidden, many users couldn't tell Ox Alpha's outputs apart from frontier-lab models for everyday tasks, which they read as evidence that most users care about cheap, "good enough" output more than which lab or how large the model is.[^the-world-s-most-popular-ai-was-a-secret-until-n-JaSC1n_xY7o]

# Takeaways

The hosts treat Ox Alpha less as a single-model story and more as a preview of where the market is heading: brand-agnostic demand for cheap, capable inference, met increasingly by Chinese labs willing to operate at a loss (likely state-backed) to seed adoption and collect user data while frontier US labs hold higher prices for genuinely frontier tasks. They remain unconvinced continual learning is real here, but treat the possibility seriously enough to flag its strategic implications — a self-improving, cheap, locally-runnable open-weight model would be attractive to enterprises and individuals wary of handing proprietary or personal data to Anthropic or OpenAI. They close skeptical of Zhipu's no-training claim and advise caution about what users paste into the free model.[^the-world-s-most-popular-ai-was-a-secret-until-n-JaSC1n_xY7o]

[^the-world-s-most-popular-ai-was-a-secret-until-n-JaSC1n_xY7o]: "The World's Most Popular AI Was a Secret... Until Now", Limitless Podcast, YouTube, 2026-08-27 [Mirrored transcript](/references/the-world-s-most-popular-ai-was-a-secret-until-n-JaSC1n_xY7o.md)

# Related topics

- [NVIDIA Just Made Its Biggest Purchase Ever](/topics/nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA.md) — same-series, same roundup week — the Z.AI/Huawei silicon story there and the Ox Alpha/Zhipu model here are the same Chinese-AI-catch-up thread
- [China's Robot Olympics Were Terrifying](/topics/chinas-robot-olympics-were-terrifying-i7M-MTH0WhU.md) — thematic pairing — China's AI stack from two angles: cheap open-weight inference here, embodied/hardware dominance there
