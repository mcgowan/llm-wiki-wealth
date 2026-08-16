---
type: Topic
title: If You Believe in AI, This is the Next Bet
description: The hosts pitch inference as AI's new moat and profile Etched — two
  24-year-old founders hardcoding the transformer architecture into silicon for
  near-100% utilization — alongside OpenAI's Jalapeno chip, Cerebras, Groq, and the
  public-market plays on the accelerated-inference trend.
tags:
- ai-inference
- etched
- custom-silicon
- nvidia
- openai-jalapeno
- ai-investing
status: stable
published_at: '2026-07-07T14:35:09+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-15T17:25:57Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-15T18:05:00Z'
sources:
- id: if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio
  resource: https://www.youtube.com/watch?v=Brlu437Iqio
  title: If You Believe in AI, This is the Next Bet
---

# Overview

The hosts make an investment case that inference — serving tokens, not pre-training — is AI's next moat, and that the market hasn't caught on. They walk through the mechanics (prefill and decode), note that inference has flipped from one-third to two-thirds of AI compute demand and is heading toward 80% by year-end, and point out the asymmetry: Nvidia holds roughly 75% of chip share yet its GPUs achieve only 30-40% utilization on inference workloads. Frontier labs now devote 40-50% of their compute to serving models rather than training them, driven by always-on AI agents, which the hosts argue makes purpose-built inference silicon the decisive advantage.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]

The centerpiece is Etched, a startup founded in 2023 by two 24-year-olds that hardcodes the transformer computation graph directly onto silicon, halving voltage to cut power ~75% and adding cluster-scale shared memory — betting everything on the transformer remaining the dominant architecture. The hosts recount the team's near-death TSMC tape-out story (aligning clock signals within 50 picoseconds after every wafer lit up red), its $800M+ raised and $1B+ in customer contracts, and a cap table including Peter Thiel, Jane Street, Brian Johnson and TSMC's venture arm. They contrast Etched with OpenAI's Broadcom-built "Jalapeno" chip — GPT-specialized but not transformer-hardcoded, taped out in nine months — and survey public proxies: Cerebras (down ~35% YTD post-IPO), MediaTek (up ~180% YTD), Broadcom, and Nvidia's $20B Groq deal.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]

# Key points

- Inference demand flipped from ~1/3 of AI compute two years ago to ~2/3 now, heading toward 80% by end of year — while Nvidia's ~75% chip share consists of GPUs not optimized for it, running at 30-40% utilization on inference.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]
- Frontier AI labs now put 40-50% of total compute toward inference rather than training, a share growing exponentially as users spin up 24/7 AI agents.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]
- Etched, founded 2023 by two 24-year-old dropouts, builds full ASIC racks (not just chips) targeting 80-90% inference utilization versus GPUs' 30-40%.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]
- Etched's two breakthroughs: hardcoding the transformer architecture into silicon at half the voltage — since power scales with voltage squared, roughly 75% less power for the same output — and a "cluster scale memory" shared pool across chips for faster answers.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]
- The company has over $1 billion in customer contracts and $800M+ raised; investors include Peter Thiel, Jane Street, Brian Johnson and TSMC's venture fund, with Bitcoin-mining ASICs cited as the proof-of-concept inspiration.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]
- Tape-out war story: the first TSMC run lit up entirely red; the fix required aligning clock signals within 50 picoseconds (light travels ~1.5 cm in that time), engineers quit calling it impossible, and the team — split between Bangalore and the US working around the clock — solved it in two weeks.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]
- The existential risk: the computation graph is hardcoded, so a post-transformer architecture would make Etched's chips useless and force a from-scratch redesign — the price of a potential 10-50x efficiency multiple.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]
- OpenAI's "Jalapeno" chip, built with Broadcom in about nine months (versus a typical 1.5-2 years), is inference-optimized and hyper-specialized for ChatGPT but deliberately not transformer-hardcoded — vertical integration the hosts consider the stronger position.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]
- The broader custom-silicon wave: Google TPUs (Ironwood), Amazon Trainium, Anthropic's rumored Samsung chip, Cerebras (public, down ~35.5% YTD), Nvidia's $20B Groq licensing acquisition, and MediaTek up ~180% YTD as a design partner.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]
- Chinese labs reaching ~90% of frontier-model capability without Nvidia GPUs is cited as proof that inference creativity, not raw training compute, is the new lever.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]
- Anthropic is rumored to turn profitable this quarter specifically on inference margins — evidence that inference is where AI-lab profits will come from at IPO time.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]
- Longer agent task durations (minutes to days, weeks, months) make faster token generation compound: compressing months of work into a fraction is both savings and acceleration, so every efficiency gain gets instantly absorbed by demand.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]

# Takeaways

The hosts' stated thesis: if you believe in agents and autonomous work, you must bet on inference chips — an asymmetric opportunity hiding in plain sight while investors obsess over memory and power bottlenecks. One host predicts Etched gets acquired by a frontier lab (Anthropic, OpenAI, or Google) within three years, since best-in-class inference requires being "one and the same" with the model lab, invoking Apple's M-series chips as the vertical-integration proof. Both disclose they've placed personal bets on the public names discussed (Etched being inaccessible as a private company), while cautioning not to count out Nvidia, whose Groq acquisition shows Jensen Huang saw the trend coming.[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]

[^if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio]: "If You Believe in AI, This is the Next Bet", Limitless Podcast, YouTube, 2026-07-07 [Mirrored transcript](/references/if-you-believe-in-ai-this-is-the-next-bet-Brlu437Iqio.md)

# Related topics

- [ChatGPT Just Designed Its Own Chip.](/topics/chatgpt-just-designed-its-own-chip-2vgWhYiW_Rc.md) — follow-up — Jalapeno joins Etched in the custom inference-silicon thesis
- [Nobody Understands How Big This Is (Cerebras IPO)](/topics/nobody-understands-how-big-this-is-cerebras-ipo-kCupZL_5Fgw.md) — same-series continuation — Cerebras IPO opened the inference-moat storyline
- [NVIDIA Just Solved Al's Biggest Problem](/topics/nvidia-just-solved-al-s-biggest-problem-VGSgaLSo4HU.md) — counterpoint — Nvidia's Rubin/Feynman roadmap versus specialized inference challengers
- [The Capex Waterfall](../../theses/topics/capex-waterfall-2026.md) — synthesis — this episode is a source for the thesis
