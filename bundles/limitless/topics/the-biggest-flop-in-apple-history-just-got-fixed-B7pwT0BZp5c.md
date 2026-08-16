---
type: Topic
title: The Biggest Flop in Apple History Just Got Fixed
description: A WWDC recap arguing Apple finally redeemed the Apple Intelligence flop — Siri
  AI powered by Google Gemini plus new on-device Apple Foundational Models, agentic
  password resets, Gaussian-splat Maps and Photos features, and a foundation laid for the
  hardware era under incoming CEO John Ternus.
tags:
- apple
- wwdc
- siri-ai
- on-device-ai
- google-gemini
- gaussian-splats
status: stable
published_at: '2026-06-09T15:34:30+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-15T17:25:57Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-15T18:35:00Z'
sources:
- id: the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c
  resource: https://www.youtube.com/watch?v=B7pwT0BZp5c
  title: The Biggest Flop in Apple History Just Got Fixed
---

# Overview

The hosts recap a WWDC they frame as Apple's redemption arc: two years after Tim Cook's Apple Intelligence announcement flopped so badly it spawned false-advertising lawsuits — and after a Siri that until yesterday couldn't say what month it was — Apple delivered AI features that demonstrably work. The headliners are Siri AI, powered by a mix of Google's 1.2-trillion-parameter Gemini model (under a leaked ~$1B/year deal that even includes access to Gemini model weights) and four to five new "Apple Foundational Models" that run on-device and on Apple's private compute servers. The hosts emphasize that the demos ran uncut and in real time — proof, not promises — showing Siri searching texts, reading the screen, recalling flights and restaurants from personal history, and acting with full device permissions: the "grounded context" personal-AI vision they've long discussed, deployed across 3.5 billion active Apple devices.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]

Beyond features, they read WWDC as foundation-laying: a novel memory architecture that streams a 20B-parameter model from flash instead of DRAM, a three-tier privacy routing system (on-device, private cloud, then Google Cloud on Nvidia GPUs — all encrypted, to the point the EU and China releases are delayed), Gaussian-splat Photos and Maps features that presage the glasses replacing the scrapped Vision Pro line, and resizable UI work pointing at a foldable iPhone. It was also Tim Cook's final WWDC before hardware chief John Ternus takes over as CEO, and despite the stock dropping ~6% on the news, the hosts argue Apple's data-plus-distribution moat makes it the best-positioned consumer AI company.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]

# Key points

- Siri AI is powered jointly by Google's Gemini (a 1.2T-parameter model, via a leaked ~$1B/year partnership including model-weight access) and Apple's own foundational models; Apple positions Siri as an "orchestrator" that could route to its own models, ChatGPT, or Claude in the future.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]
- Four to five Apple Foundational Models were announced (LLM, voice, transcription, AFM Cloud, AFM Cloud Image), running locally and on private compute; developers get free, near-instant local edge inference for their apps.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]
- Demos were shown uncut in real time: Siri finding a song mentioned in texts and playing it, reading an Instagram screen to route navigation, setting a timer keyed to an iOS update's remaining time, and retrieving last month's British Airways flight to Budapest from email/calendar context.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]
- Architecture breakthrough per the hosts: a 20B-parameter model stored in NAND flash rather than forced into DRAM, with per-prompt weight processing and DRAM/SRAM handoffs — enabled by Apple's silicon supply-chain moat.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]
- Three-tier routing: simple prompts run fully on-device (encrypted, works offline), medium requests hit Apple's private cloud, and heavy jobs go to Google Cloud on Nvidia GPUs — all encrypted; EU and China launches are delayed because regulators won't allow that level of encryption/privacy.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]
- Standout agentic feature: the Passwords app will autonomously reset compromised or reused passwords — logging into sites in the background and updating credentials — while a bill-splitting flow lets a group photograph a receipt, assign items, and settle via Apple Pay.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]
- Photos gains three generative pillars — Clean Up (context-aware object/face repair), Reframe (converts photos into 3D Gaussian splats to re-shoot framing after the fact), and Extend (hyperrealistic outpainting) — all on the local visual model.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]
- Apple Maps gets photorealistic 3D Gaussian-splat flyovers, which the hosts read as infrastructure for future glasses: splats are low-bandwidth, high-fidelity reality capture suited to on-device rendering; Vision Pro is reportedly off the upgrade path in favor of glasses.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]
- Pricing model: unlimited free on-device inference, with private-cloud overflow absorbed into existing iCloud storage tiers rather than a separate AI subscription — which the hosts think threatens frontier-lab subscriptions since most people need context, not frontier intelligence.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]
- The catch: roughly 75% of the new AI features won't run on the iPhone 16 — the phone marketed as "built for Apple Intelligence" — requiring iPhone 17/18-class chips, which the hosts flag as another potential false-advertising problem.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]
- Siri's leaked system prompt repeatedly stresses "visual richness" — instructing the model to see and think like the user and make visually rich choices — which the hosts found unlike any Claude or ChatGPT system prompt.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]
- Context and transition: features roll out by end of year with iOS 27 (developer access now, ~$100 membership); this was Tim Cook's last WWDC after a 15-year, ~2,200% stock run, with hardware specialist John Ternus taking over before September's iPhone event; Apple stock fell about 6% on the announcement.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]

# Takeaways

The hosts conclude Apple is finally taking AI seriously and that this deliberately unflashy, stability-first WWDC was "mission success": fixing everything that should have worked, killing no startups, and handing John Ternus a feature-complete software foundation to build the next hardware generation on — a foldable this year, camera-equipped earbuds possibly this fall, and glasses around 2028, colliding head-on with OpenAI's device. Investment-wise they call the 6% stock drop buy-the-rumor-sell-the-news and are long-term bullish: Apple's moats are unmatched personal data, 3.5 billion devices of distribution, and proof that small private on-device models are sufficient for most consumers — an outcome that could dent frontier-lab subscription businesses, with Google the only company positioned to compete and currently renting its model to Apple instead.[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]

[^the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c]: "The Biggest Flop in Apple History Just Got Fixed", Limitless Podcast, YouTube, 2026-06-09 [Mirrored transcript](/references/the-biggest-flop-in-apple-history-just-got-fixed-B7pwT0BZp5c.md)

# Related topics

- [How Google Just TOOK OVER the iPhone: Gemini-Powered Siri](/topics/how-google-just-took-over-the-iphone-gemini-powe-SKivzc934Go.md) — outcome — Gemini-powered Siri prediction lands at WWDC with Siri AI launch
- [Apple's Answer to their $1T AI Problem: New CEO John Ternus](/topics/apple-s-answer-to-their-1t-ai-problem-new-ceo-jo-OS924Vt6O-k.md) — same-series continuation — Ternus-era Apple AI strategy delivers its first WWDC
- [Apple's Biggest AI Announcement This Week (Not MacBook Neo)](/topics/apple-s-biggest-ai-announcement-this-week-not-ma-C8v_YLkvLkU.md) — shared-mechanism — on-device local models as Apple's capex-free AI path
