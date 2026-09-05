---
type: Topic
title: NVIDIA Just Made Its Biggest Purchase Ever
description: Nvidia posts a record quarter (~$100B in 3 months, 100% YoY) and acquires Hugging
  Face for $13B to lock in the open-weights layer of AI, plus a weekly roundup covering Chinese
  silicon powering a frontier-competitive open model, Waymo's 20x cheaper on-device chip, and
  Tesla's $25K Cybercab rollout.
tags:
- nvidia
- open-source-ai
- china
- autonomous-vehicles
- semiconductors
- ai-chips
status: stable
published_at: '2026-08-28T14:24:39+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-30T02:18:06Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-30T02:45:00Z'
sources:
- id: nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA
  resource: https://www.youtube.com/watch?v=cKA6HyrxAGA
  title: NVIDIA Just Made Its Biggest Purchase Ever
---

# Overview

Nvidia reported a record quarter — nearly $100B in revenue over three months, growing 100% year-over-year, with quarterly revenue now exceeding the annual revenue of roughly 480 S&P 500 companies and guidance raised from 44% to 70% YoY growth for 2028 — sending its stock up 7% and prompting almost every bank to raise its price target, the highest at $420/share.[^nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA] The same week, Nvidia acquired Hugging Face, the leading open-source AI model hosting platform (home to ~3 million models), for $13 billion — roughly 50x Hugging Face's revenue — its third major open-source investment after a reported $9B Poolside deal and tens of billions committed to its own Nemotron open models. The hosts read this as Jensen Huang hedging against customers (OpenAI, Google, Amazon) building custom chips to escape Nvidia's GPUs: open-weights inference is where token volume is shifting since it's cheaper and increasingly "good enough," and all of those open models still need to run on Nvidia silicon regardless of who trains the frontier model.[^nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA] One host speculates the deal is also a backdoor into cloud/inference services — competing with AWS and GCP margins — since Hugging Face's inference product routes to neocloud providers that buy Nvidia chips, creating a circular business loop.[^nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA]

# Key points

- Nvidia's GPU price increases (~15%, largely passed through from soaring memory costs) and continued 70–85% market share despite export bans to China (Nvidia made its record quarter selling zero chips to China) underline Jensen Huang's dismissive response to OpenAI's in-house "Jalapeno" chip: a specialized ASIC unproven at scale versus Nvidia's 33-year-old generalized-GPU moat.[^nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA]
- A previously-anonymous free model that generated "100+ trillion tokens" for a week was revealed to be Z.AI's GLM 5.3 Flash — priced at 15¢/million tokens, understands video/audio/text, and benchmarks near Opus-tier agentic performance — notable because it ran entirely on Chinese silicon (Huawei's chip cluster), the first time Chinese hardware has produced AI output at this scale and quality, roughly 6 months after Chinese chips were assessed as ~2.5 years behind.[^nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA]
- Waymo unveiled a new in-car chip (its "Ohigh" vehicle) that is 20x more powerful and moves all compute on-device rather than relying on a cloud hybrid, cutting the vehicle's sensor-hardware cost from ~$125K to ~$25K — while Tesla's Cybercab, using an 8-camera smartphone-style sensor stack, targets a full ~$25K all-in cost (vehicle plus sensors) and launches robotaxi service September 3 in Austin, Dallas, Houston, Miami, Orlando, and Tampa.[^nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA]
- Leopold Aschenbrenner's Situational Awareness fund is now under SEC investigation, with subpoenas issued to banks that facilitated the fund over insider-trading suspicions tied to his wife's role as Anthropic's chief of staff; the hosts are skeptical the probe amounts to much and note the fund remains up despite recent losses.[^nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA]
- A new robotics breakthrough uses "in-context learning": shown a single 30-second video of a task (e.g., making pancakes), a robot can replicate it, generalize past the demonstrator's mistakes, and improvise with substitute tools (recognizing a banana swapped in for a brush handle and still completing the task) — the hosts frame this as a step toward flexible, non-hardcoded household robots.[^nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA]
- Apple's hardware event is set for September 19, expected to unveil the iPhone 18 Pro and a foldable device (Siri/Apple Intelligence release to follow), and will be the first keynote led by Apple's new CEO rather than Tim Cook.[^nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA]

# Takeaways

The hosts frame Nvidia's week as proof its moat is widening rather than narrowing: even as OpenAI, Google, and Amazon build custom silicon, Nvidia is buying up the open-source layer (Hugging Face, Poolside, Nemotron) to ensure that whichever models win — frontier or open-weight — still run on its GPUs, while continuing to post record growth without even selling into China. They treat the Z.AI/Huawei result as the more unsettling story of the week: Chinese silicon closing what was a 2.5-year hardware gap in roughly six months under export-ban pressure, arriving in the same week as China's dominant robot-Olympics showing — read together as evidence China is compounding leads in inference silicon, robotics, and open models simultaneously. On autonomy, they read Waymo's cost collapse and Tesla's imminent multi-city Cybercab launch as a genuine inflection point for robotaxi economics, since per-mile cost falling below vehicle-ownership cost is what unlocks mass adoption.[^nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA]

[^nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA]: "NVIDIA Just Made Its Biggest Purchase Ever", Limitless Podcast, YouTube, 2026-08-28 [Mirrored transcript](/references/nvidia-just-made-its-biggest-purchase-ever-cKA6HyrxAGA.md)

# Related topics

- [The World's Most Popular AI Was a Secret... Until Now](/topics/the-world-s-most-popular-ai-was-a-secret-until-n-JaSC1n_xY7o.md) — same-series, same roundup week — the Z.AI/Huawei silicon result mentioned here is the same stealth-model story covered in depth there
- [China's Robot Olympics Were Terrifying](/topics/chinas-robot-olympics-were-terrifying-i7M-MTH0WhU.md) — same-series, same roundup week — read together as evidence China is compounding leads in silicon, robotics, and open models simultaneously
- [Wall Street Does It Again...](../../fx-evolution/topics/wall-street-does-it-again-ZJjuYLZ25ak.md) — cross-bundle corroboration — a different channel's read on the same Nvidia earnings beat and AWS GPU commitment
- [This Doesn't Happen Often...](../../fx-evolution/topics/this-doesn-t-happen-often-q8pyyW-yteg.md) — cross-bundle corroboration — another channel's pre-earnings setup for the same Nvidia print covered here
- [The UNTHINKABLE is About to Happen to AMD & NVIDIA](../../david-carbutt/topics/the-unthinkable-is-about-to-happen-to-amd-nvidia-3fc56wCjDK8.md) — shared theme, cross-bundle — Chinese open-source silicon (GLM on Huawei chips here, Jevons-paradox chip-demand growth there) as the same China-catch-up story from two angles
