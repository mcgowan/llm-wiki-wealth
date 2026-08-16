---
type: Topic
title: Nobody Understands How Big This Is (Cerebras IPO)
description: On the eve of Cerebras's 20x-oversubscribed ~$4.8B IPO, the hosts break
  down its wafer-scale SRAM chip architecture, the $10B OpenAI backing behind Codex
  Spark, and the bull and bear cases for the first real challenge to Nvidia's
  inference moat.
tags:
- cerebras
- ai-chips
- ipo
- nvidia
- inference
- openai
status: stable
published_at: '2026-05-12T13:45:10+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-15T17:25:57Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-15T18:05:00Z'
sources:
- id: nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw
  resource: https://www.youtube.com/watch?v=kCupZL_5Fgw
  title: Nobody Understands How Big This Is (Cerebras IPO)
---

# Overview

Recorded the day before Cerebras goes public, the episode frames the IPO as the first real threat to Nvidia's AI-chip monopoly and the first AI hardware listing of a coming IPO wave. The hosts open with courtroom testimony from an OpenAI co-founder that he and Ilya Sutskever calculated AGI would take 15 years — until Cerebras-style hardware cut the estimate to five. They explain the "pizza problem": instead of dicing a silicon wafer into small chips, Cerebras keeps the whole dinner-plate-sized wafer as one chip, fitting 1.2 trillion transistors (versus Nvidia's 21.5 billion) with memory and processors co-located, powered by SRAM rather than the slower DRAM/HBM stack — the source of its lightning-fast inference at a moment when JPMorgan sizes inference at 10-50x the training market.[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]

The proof point is OpenAI: a ~$10 billion investment with rights to Cerebras chip designs, and GPT Codex Spark — Codex's near-zero-latency fast mode — already running on Cerebras silicon at scale. Demand for the IPO forced revised terms (20x oversubscribed, raise lifted from $3.5B at ~$115/share to ~$4.8B at $150), and the hosts weigh the bull case (OpenAI alignment, Amazon Bedrock distribution, insatiable token demand) against the bear case (51x revenue, a 44GB-per-chip memory ceiling, CUDA's moat, and OpenAI simultaneously building its own silicon with Broadcom and MediaTek).[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]

# Key points

- An OpenAI co-founder testified that he and Ilya Sutskever calculated AGI would take 15 years until discovering hardware like Cerebras's, which could get there in five — framing access to the chip as potentially deciding who builds AGI first.[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]
- Wafer-scale design: the whole uncut wafer is the chip — 1.2 trillion transistors versus Nvidia's 21.5 billion, roughly 50x more data on-chip, with memory and processing co-located so data barely travels.[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]
- The IPO was 20x oversubscribed, forcing revised terms: from $3.5B at ~$115/share to ~$4.8B at $150/share, about $1.3B above plan — versus Nvidia's own IPO at roughly an $800M valuation.[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]
- OpenAI invested ~$10B (commitments cited up to $20B) with rights to Cerebras chip designs; Sam Altman and Greg Brockman are also personally invested.[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]
- GPT Codex Spark, Codex's near-zero-latency fast mode, runs on Cerebras chips — proving the architecture at frontier-model scale, though fast mode costs about 1.5x standard.[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]
- Benchmarks cited: ~2,500 tokens/second on Llama 4 Maverick (2x+ Nvidia's flagship Blackwell) and 20x faster than Nvidia on Llama 3.1 70B.[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]
- The SRAM edge: Cerebras uses static RAM (instant recall, no constant refresh — likened to SSD vs. HDD) where 99.9% of GPUs use DRAM-based high-bandwidth memory that can't feed data fast enough.[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]
- JPMorgan estimates the inference market at 10-50x the size of training; Nvidia's $20B Groq acquisition and Google's TPU-driven run past Nvidia's market cap validate the custom-inference-silicon thesis.[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]
- Distribution is solved, per the hosts: the OpenAI partnership reaches ~1 billion weekly active users, and Cerebras chips are integrated into Amazon's Bedrock enterprise platform.[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]
- Bear case: 51x revenue (versus Mag 7 at ≤20x), typical IPO pops of 30-80% mean retail buys at a premium, a 44GB on-chip memory ceiling threatens multimodal/long-context scaling, CUDA remains a powerful moat, and OpenAI's own Broadcom/MediaTek silicon could eventually replace Cerebras.[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]
- The IPO wave context: SpaceX, OpenAI, Anthropic, Databricks, ByteDance and possibly Stripe could bring a combined ~$3.6 trillion to market; Anthropic secondaries are trading near a trillion-dollar valuation and its ARR hit $45B with a $100B year-end target.[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]

# Takeaways

Both hosts land bullish and say they plan to participate — one waiting past the open to dodge the typical 30-80% IPO pop, reasoning the company will simply be better in 6 and 12 months; the other happy to buy at under 10% of Nvidia's market cap. Their core thesis: as long as the world needs ever more tokens and tokens generate profit, whoever produces and distributes them fastest wins, and Cerebras — with SRAM ingenuity, OpenAI alignment, and solved distribution — is the first public way to own that trend, while acknowledging skeptics who see a retail liquidity event and possible bubble-popping as later, larger IPOs drain the market.[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]

[^nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw]: "Nobody Understands How Big This Is (Cerebras IPO)", Limitless Podcast, YouTube, 2026-05-12 [Mirrored transcript](/references/nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw.md)

# Related topics

- [Elon vs Sam Altman: The $134 Billion Lawsuit Could End OpenAI](/topics/elon-vs-sam-altman-the-134-billion-lawsuit-could-ZyUTPQsTjUc.md) — same-series continuation — the $10B OpenAI-Cerebras deal that seeded this IPO
- [ChatGPT Just Designed Its Own Chip.](/topics/chatgpt-just-designed-its-own-chip-2vgWhYiW_Rc.md) — shared-mechanism — custom inference silicon chipping at Nvidia's moat
- [If You Believe in AI, This is the Next Bet](/topics/if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio.md) — same-series continuation — Cerebras IPO opened the inference-moat storyline
