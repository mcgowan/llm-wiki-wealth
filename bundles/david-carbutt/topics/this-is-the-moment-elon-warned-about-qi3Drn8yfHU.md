---
type: Topic
title: This Is The Moment Elon Warned About
description: "Builds Dan Ives's trillion-dollar Tesla autonomy valuation from scratch: 10 billion FSD miles, crowd-sourced disengagement rates jumping to 9,000+ miles on v14.1, a 20-cent-per-mile Cybercab cost model, and the fragile assumptions — regulatory timing and ~80% market share — the math depends on."
tags:
- tesla
- fsd
- robotaxi
- cybercab
- waymo
- dan-ives
status: stable
published_at: '2026-05-16T12:01:21+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-16T06:10:39Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-16T16:46:00Z'
sources:
- id: this-is-the-moment-elon-warned-about-qi3Drn8yfHU
  resource: https://www.youtube.com/watch?v=qi3Drn8yfHU
  title: This Is The Moment Elon Warned About
---

# Overview

Prompted by Dan Ives's claim that Tesla's autonomy business is worth a trillion dollars, David Carbutt walks through the full valuation model in public — from raw safety data to cost per mile to the earnings multiple — showing where it holds and where it doesn't. The data foundation: as of May 2026, Tesla's FSD has accumulated over 10 billion miles (about 3.8 billion harder city miles), versus roughly 200 million fully autonomous miles for Waymo's fleet — a data lead that matters because autonomy systems learn from edge-case exposure that can't be manufactured. Crowd-sourced disengagement tracking (Tesla doesn't publish official figures) shows a non-linear improvement curve: ~190 miles between critical disengagements on v12.3, mixed regression on v12.5 (128-183 miles), ~493 miles on v13, and over 9,000 miles reported on v14.1 — approaching the ~10,000-mile bar most experts set for dropping the safety driver, though Carbutt cautions the last 10% of edge cases gets exponentially harder.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]

The cost side is where Tesla diverges from competitors: Waymo's all-in operating cost is estimated around $0.80-1.20 per mile (lidar, mapping, remote monitoring), while Musk's claimed 20-cent Cybercab target roughly pencils out — ~3 cents depreciation ($30K vehicle over a million-mile life), ~1.6 cents electricity, ~2 cents maintenance/cleaning, ~2.5 cents insurance, about 9 cents in hard costs plus overhead — with no cloud-compute cost per mile because FSD inference runs on-device. The trillion-dollar math: 1 million robotaxis doing ~180,000 miles/year at $0.50/mile is $90 billion gross revenue at 60% margin, $54 billion gross profit, and a 20x multiple yields $1 trillion. Coherent, Carbutt says, but fragile: regulatory approval must land on schedule through 2026-2028, and Ives's model requires Tesla capturing something like 80% of the autonomous vehicle market against Waymo, Baidu, WeRide, and Pony.ai.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]

# Key points

- As of May 2026, Tesla FSD has over 10 billion cumulative miles, including ~3.8 billion city miles — the hard kind with pedestrians, cyclists, and unprotected lefts — while Waymo has passed roughly 200 million fully autonomous miles.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]
- Crowd-sourced disengagement data: v12.3 ~190 miles between critical disengagements, v12.5 mixed/regressed (128-183), v13 ~493, and v14.1 over 9,000 miles per critical intervention on some trackers — long plateaus punctuated by sharp jumps, typical of end-to-end neural net training.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]
- The insurability bar: most experts put ~10,000 miles between serious mistakes as the threshold for dropping the safety driver; v14.1 may be close, but each new percentage point of reliability costs exponentially more miles, time, and compute.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]
- Waymo's operating cost is commonly estimated around $1 per mile (range $0.80-1.20) including lidar hardware, HD mapping, and remote monitoring; a supervised Tesla robotaxi is modeled around $0.60.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]
- The Cybercab 20-cent target built bottom-up: 3¢ depreciation ($30,000 vehicle, million-mile lifespan), 1.6¢ electricity (12¢/kWh at 6-7 mi/kWh), 2¢ maintenance/cleaning, 2.5¢ insurance/regulatory — ~9¢ hard costs, reaching ~20¢ with overhead; ARK Invest's analysis aligns.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]
- No meaningful cloud-compute cost per mile: FSD inference runs locally on Tesla's in-house chip, training happens at HQ clusters and ships via OTA updates, so per-mile costs don't rise as the fleet grows — unlike cloud-dependent architectures.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]
- The trillion-dollar formula: 1 million vehicles x 180,000 miles/year (20 hours/day at 25 mph) x $0.50/mile = $90B gross revenue; at 20¢ cost that's a 60% margin and $54B gross profit; a 20x multiple gives $1 trillion for autonomy alone.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]
- Fragile assumption one: regulatory approval on the modeled 2026-2028 timeline — California historically moves slower than analysts predict and a federal framework is still being written; each year of delay compresses the DCF.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]
- Fragile assumption two: Dan Ives's numbers need Tesla to capture ~80% of the autonomous vehicle market, while Waymo has a live commercial product in multiple cities and Chinese players (Baidu, WeRide, Pony.ai) are scaling fast.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]
- A structural caveat: a robotaxi fleet is a physical service, not pure software — every ride needs a depreciating vehicle that consumes power, needs cleaning, and faces local regulation, so marginal cost is not zero and the software multiple isn't automatic.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]
- Hardware economics: even at $3-5K per solid-state lidar sensor, a ~$4,000 per-vehicle premium means a million Waymos cost $4 billion more to equip than a million Cybercabs, before maintenance on mechanical/vibration-sensitive sensors versus Tesla's passive cameras.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]
- Safety data from Tesla's latest FSD safety report: one major collision per ~5.3 million miles on FSD supervised in North America, versus ~2.18 million miles for manually driven Teslas with active safety and ~600,000 miles for the US average.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]

# Takeaways

Carbutt concludes the trillion-dollar math is coherent but fragile — the cost structure, margin, and multiple are each individually plausible, but regulatory timing, ~80% market capture, and the software-platform categorization all have to be approximately right simultaneously. His watch list: disengagement rates version by version, Cybercab cost per mile off the production line, revenue per mile as the Austin commercial deployment scales, and whether analysts re-rate Tesla as a platform business or keep it "in an automotive box." Twelve months of disengagement data, the regulatory calendar, and Cybercab's commercial deployment (or delay) will each update the formula.[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]

[^this-is-the-moment-elon-warned-about-qi3Drn8yfHU]: "This Is The Moment Elon Warned About", David Carbutt, YouTube, 2026-05-16 [Mirrored transcript](/references/this-is-the-moment-elon-warned-about-qi3Drn8yfHU.md)

# Related topics

- [Elon Musk’s Making BIGGEST Bet in Industrial History!](/topics/elon-musks-making-biggest-bet-in-industrial-hist-6txojvSOkGg.md) — continuation — Cybercab cost model feeds the trillion-dollar valuation math
- [Dan Ives on Tesla: Nobody is Ready for TESLA’s HUGE 2026](/topics/dan-ives-on-tesla-nobody-is-ready-for-teslas-hug-7q8-WKKWIck.md) — same-series continuation — Ives's trillion-dollar autonomy math built from scratch
- [Tesla's About to OBLITERATE Everyone.](/topics/tesla-s-about-to-obliterate-everyone-_QxcdVefadY.md) — same-series continuation — the 20-cent-per-mile model built into valuation
- [Tesla’s Robotaxi Fleet's About to Go Vertical](/topics/teslas-robotaxi-fleet-s-about-to-go-vertical-P3c5vQAss8U.md) — counterpoint — trillion-dollar autonomy math versus 20-car reality
- [Elon Musk: Prepare for a 100X!](/topics/elon-musk-prepare-for-a-100x-ptA9Vby9TVM.md) — continuation — FSD-miles advantage built into Ives's trillion-dollar autonomy valuation
- [Dan Ives: Elon & Jensen’s AI Tsunami](/topics/dan-ives-elon-jensens-ai-tsunami-zOv83PnA1Bs.md) — outcome — Ives trillion-dollar autonomy valuation built out from these targets
- [Gene Munster: Tesla About to go Vertical](/topics/gene-munster-tesla-about-to-go-vertical--J2aDnyohbA.md) — same-series continuation — FSD miles and disengagement data built into valuation
