---
type: Topic
title: Watchlist 2026
description: "The research desk's ranked candidate pool: 234 securities mined from
  1,741 attributed claims across 430 curated 2026 episodes of FX Evolution,
  Limitless FM, and David Carbutt — scored by coverage volume and cross-channel
  corroboration, with stance mix and the load-bearing claims per name."
tags:
- watchlist
- research-desk
- securities
- ai-trade
- cross-channel
status: stable
generated:
  by: llm-wiki-skill/claude
  at: '2026-08-17T05:30:00Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-17T05:30:00Z'
sources:
- id: fx-evolution-topics
  resource: ../../fx-evolution/topics/index.md
  title: fx-evolution bundle (139 curated episodes, 2026)
- id: limitless-topics
  resource: ../../limitless/topics/index.md
  title: limitless bundle (115 curated episodes, 2026)
- id: david-carbutt-topics
  resource: ../../david-carbutt/topics/index.md
  title: david-carbutt bundle (166 curated episodes, 2026)
- id: theses
  resource: ../../theses/topics/index.md
  title: theses bundle (ten cross-channel market theses, 2026)
- id: claims-ledger
  resource: ../references/raw/security-claims-2026.jsonl
  title: full mined claims ledger (1,402 records, JSONL)
---

# Watchlist 2026

The candidate pool for the research desk: every security that the three source
channels made concrete, attributable claims about during 2026, ranked so we can
decide which names earn full dossiers. Everything below reports the channels'
views, attributed to who said it — none of it is advice, and the desk's job is
to organize the evidence, not to endorse it.[^fx-evolution-topics][^limitless-topics][^david-carbutt-topics]

## Method

Eight mining passes read all 420 non-theses topics (fx-evolution 139, limitless
115, david-carbutt 166) and emitted one record per (security, episode) pair:
ticker, venue, date, stance (bullish/bearish/mixed/factual), the named claimant,
and the claim with its numbers. After dedup: **1,402 records across 196 distinct
securities**. A ninth pass (`slice: 8`, 2026-08-19) added the eight episodes
published 2026-08-17 through 08-20; a tenth pass (`slice: 10`, 2026-09-05)
added the 26 episodes published 2026-08-16 through 09-04 across all three
channels, bringing the ledger to **1,741 records across 234 distinct
securities and 430 episodes**. The board below was **rescored on 2026-09-05
against the full ledger** (all ten passes); the dated sections under "Since
the last scoring pass" summarize what each later pass changed and are kept as
the judgment trail. The full ledger is preserved in
[references/raw/security-claims-2026.jsonl](../references/raw/security-claims-2026.jsonl)[^claims-ledger]
so dossiers can pull their evidence without re-mining.

Score = mentions × distinct channels covering the name (max 3). A contested
stance mix is not a penalty — names the channels fight about are exactly where
a dossier earns its keep. Indexes and commodities were excluded unless reachable
through a tradeable ETF; private companies carry a lowercase slug and venue
`pre-ipo`.

Two names straddle the year's IPOs: **SpaceX** appears as `spacex` (pre-IPO,
through June 18) and `SPCX` (listed June 12; 83 combined mentions — second only
to Nvidia), and **Cerebras** as `cerebras`/`CBRS` around its May listing.

## The board

| # | Ticker | Name | Venue | Mentions | Channels | Bull | Bear | Mixed | Window |
|--:|--------|------|-------|---------:|---------:|-----:|-----:|------:|--------|
| 1 | NVDA | Nvidia | public | 174 | 3 | 72 | 24 | 41 | 01-02 – 09-04 |
| 2 | TSLA | Tesla | public | 109 | 3 | 58 | 15 | 14 | 01-02 – 09-04 |
| 3 | anthropic | Anthropic | pre-ipo | 97 | 3 | 55 | 4 | 23 | 01-02 – 09-04 |
| 4 | openai | OpenAI | pre-ipo | 75 | 3 | 17 | 13 | 29 | 01-02 – 09-04 |
| 5 | GOOGL | Alphabet | public | 62 | 3 | 36 | 11 | 8 | 01-05 – 09-04 |
| 6 | MU | Micron | public | 53 | 3 | 27 | 10 | 14 | 01-06 – 08-28 |
| 7 | spacex | SpaceX (pre-IPO) | pre-ipo | 53 | 3 | 36 | 3 | 9 | 01-02 – 08-16 |
| 8 | META | Meta Platforms | public | 46 | 3 | 9 | 16 | 12 | 01-02 – 09-04 |
| 9 | SNDK | SanDisk | public | 42 | 3 | 11 | 18 | 11 | 02-17 – 08-19 |
| 10 | AAPL | Apple | public | 40 | 3 | 17 | 6 | 7 | 01-02 – 09-04 |
| 11 | MSFT | Microsoft | public | 40 | 3 | 18 | 13 | 4 | 01-02 – 08-25 |
| 12 | SPCX | SpaceX (listed) | public | 39 | 3 | 17 | 11 | 6 | 06-18 – 08-25 |
| 13 | AMZN | Amazon | public | 26 | 3 | 10 | 8 | 1 | 01-02 – 08-28 |
| 14 | SKYN | SK Hynix | public | 26 | 3 | 18 | 3 | 2 | 01-06 – 08-25 |
| 15 | ORCL | Oracle | public | 25 | 3 | 1 | 22 | 1 | 01-02 – 08-25 |
| 16 | PLTR | Palantir | public | 37 | 2 | 24 | 7 | 5 | 01-17 – 08-27 |
| 17 | AMD | AMD | public | 24 | 3 | 11 | 7 | 4 | 01-14 – 09-01 |
| 18 | TSM | TSMC | public | 20 | 3 | 7 | 1 | 5 | 01-05 – 08-18 |
| 19 | INTC | Intel | public | 17 | 3 | 9 | 4 | 2 | 01-18 – 08-19 |
| 20 | xai | xAI (merged into SpaceX in Feb) | pre-ipo | 24 | 2 | 11 | 0 | 8 | 01-02 – 08-20 |
| 21 | SSNLF | Samsung Electronics | public | 16 | 3 | 11 | 3 | 2 | 01-02 – 08-25 |
| 22 | IGV | iShares Expanded Tech-Software ETF | etf | 23 | 2 | 14 | 3 | 5 | 02-03 – 08-19 |
| 23 | IBIT | iShares Bitcoin Trust | etf | 45 | 1 | 16 | 7 | 12 | 01-02 – 09-04 |
| 24 | QQQ | Invesco QQQ | etf | 22 | 2 | 0 | 8 | 8 | 02-24 – 09-03 |
| 25 | CRWV | CoreWeave | public | 13 | 3 | 10 | 2 | 1 | 02-17 – 08-18 |
| 26 | SMH | VanEck Semiconductor ETF | etf | 19 | 2 | 2 | 11 | 5 | 04-08 – 09-03 |
| 27 | AVGO | Broadcom | public | 11 | 3 | 5 | 4 | 1 | 01-22 – 09-03 |
| 28 | CRM | Salesforce | public | 12 | 2 | 7 | 2 | 3 | 01-29 – 08-30 |
| 29 | MRVL | Marvell | public | 8 | 3 | 4 | 1 | 2 | 06-02 – 09-03 |
| 30 | NBIS | Nebius | public | 8 | 3 | 4 | 2 | 1 | 02-17 – 08-19 |
| 31 | MSTR | Strategy (MicroStrategy) | public | 11 | 2 | 1 | 7 | 2 | 02-02 – 07-08 |
| 32 | JPM | JPMorgan | public | 10 | 2 | 3 | 5 | 1 | 02-07 – 07-16 |
| 33 | CRWD | CrowdStrike | public | 9 | 2 | 7 | 2 | 0 | 01-17 – 08-11 |
| 34 | UBER | Uber | public | 6 | 3 | 0 | 2 | 2 | 01-13 – 09-03 |
| 35 | GLD | SPDR Gold Shares | etf | 17 | 1 | 10 | 3 | 3 | 02-02 – 09-04 |
| 36 | SPY | SPDR S&P 500 ETF | etf | 16 | 1 | 1 | 7 | 4 | 06-09 – 09-04 |
| 37 | BRK.B | Berkshire Hathaway | public | 8 | 2 | 1 | 0 | 3 | 04-14 – 08-18 |
| 38 | QCOM | Qualcomm | public | 5 | 3 | 2 | 1 | 0 | 03-11 – 06-30 |
| 39 | DRAM | Roundhill Memory ETF | etf | 7 | 2 | 2 | 3 | 1 | 05-05 – 06-08 |
| 40 | TLT | iShares 20+ Year Treasury Bond ETF | etf | 13 | 1 | 0 | 11 | 2 | 08-16 – 09-02 |

193 further names sit below the cut in the ledger, most with 1–3 mentions —
just below it: XLE, XLF, NFLX, cerebras/CBRS, ASML, BMNR, and PANW.

**What the 2026-09-05 rescore moved.** Alphabet overtook pre-IPO SpaceX for
the #5 slot (62 mentions, the most-added name of 13F season). Five names
entered the board, all of them macro tells rather than stock picks: **CRM**
(the software-rotation winner, +22.5% on the Claude integration), **GLD**,
**SPY**, **BRK.B**, and **TLT** — the Treasury ETF arriving at #40 on three
weeks of coverage alone, 11 of 13 mentions bearish, pure product of the
August intervention arc. The hedging tone is visible in the index rows: QQQ
(0 bull / 8 bear) and SMH (2 bull / 11 bear) read as the channels' short
book. ASML, BMNR, PANW, XLE, and cerebras slipped just below the cut;
nothing else left the board.[^claims-ledger]

## Tier 1 — the names all three channels argue about

**NVDA** — the most-covered security by a wide margin, and genuinely contested.
Bulls: Gerstner ("terribly undervalued" at 13–14x fully-taxed forward earnings
with ~$1T of orders), Huang's token-factory framing, Karp naming it one of the
"four true winners." Bears: Burry short (refreshed in August, citing the $500B
private-equity-style GPU-financing MOU), Aschenbrenner's ~$9B put book, and
FX Evolution's standing observation that Nvidia has underperformed the
semiconductor complex for nearly two years.

**TSLA** — the David Carbutt channel's conviction name (60% of his portfolio):
robotaxi unit economics (~20–25¢/mile), Optimus scaling, AI5 silicon, and the
hardware→software margin shift. Counterweights: only ~20 unsupervised robotaxis
against Waymo's ~3,000, Optimus deployments in the hundreds against Unitree's
5,500 shipped, and a 14–15% one-day drop after the $200B AI-spend announcement
in July.

**Memory complex (MU / SKYN / SSNLF / SNDK)** — the year's defining trade in
all three corpora: supply sold out through 2027–28, ~80%+ gross margins,
Samsung briefly the world's most profitable company. Micron at ~6–7x forward
earnings even after a $1T market cap is the bulls' exhibit A (Carbutt, Morgan
Stanley, UBS buyback math, Karp); the bears' exhibit is the dark-pool record
prints stacked at every top and the 40–50% drawdowns that followed (FX
Evolution flagged SanDisk's peak within days). SK Hynix's July Nasdaq listing
(7x oversubscribed) added a direct US vehicle.

**SPCX** — went public June 12 at ~$2.1T (largest IPO ever), round-tripped
below the offer through lockup unlocks, then re-rated on its first earnings
($7.81B, +92%; AI segment +247%). Cathie Wood bought the crash; Grantham
called the valuation absurd. The desk's cleanest "story vs price" case study.

**Anthropic / OpenAI (pre-IPO)** — Anthropic is the channels' consensus
quality asset (first profitable lab, ~$45–47B ARR claims, 9 of Fortune 10),
with the export-control shutdown in June as the demonstrated tail risk. OpenAI
is the contested one: an SemiAnalysis-cited ~$21B 2025 operating loss and
serial infrastructure cancellations against ~900M weekly users and the S-1 on
file. Both matter to public names through the IPO-wave liquidity thesis.

**ORCL** — the corpus's designated canary: 21 of 24 mentions bearish, CDS
above 210bps (widest since the GFC) while the stock sits ~60–68% off its peak.
Watched not as a long but as the tripwire for the whole debt-funded capex
trade.

**Megacap platforms (GOOGL / MSFT / META / AMZN / AAPL)** — all covered, all
two-sided: Google's $460–514B cloud backlog vs the DeepMind exodus and
100-year bonds; Microsoft's Azure +43% and $678B RPO vs the February software
de-rating; Meta's ad-revenue AI proof vs free cash flow down 91%; Amazon's AWS
reacceleration vs Bezos filing to sell; Apple rewarded precisely for spending
nothing on AI capex.

**PLTR** — two-channel (Carbutt + FX Evolution): twelve straight quarters of
accelerating growth and Rule-of-40 at 155 against Burry's refreshed short and
a >100x multiple. The purest "great company vs impossible price" file.

## Thematic clusters below the board

- **Power layer** — BE (Aschenbrenner's 13F 10x, Oracle 2.4GW deal), GEV
  ("the TSMC of power," orders booked through 2031), CEG, plus the
  grid-access neoclouds IREN / APLD / CLSK he rotated into.
- **Neoclouds** — CRWV (three channels; $104B backlog vs $35B debt and
  interest eating 26% of revenue), NBIS ("the grown-up neocloud," +454%
  revenue — with Burry shorting it), cerebras.
- **Optics & interconnect** — MRVL (Huang's "next trillion-dollar company"),
  LITE, GLW, ALAB (Gavin Baker's bottleneck thesis), AVGO (Jalapeno ASIC,
  TPU franchise).
- **Semicap** — ASML, LRCX, AMAT, KLAC: Carbutt's "safer chip-shortage play,"
  though ASML also sits in Aschenbrenner's short book.
- **Cybersecurity** — CRWD and PANW: Ives table-pounders that sold off on
  every Claude/Mythos capability release, then printed record quarters as AI
  attacks multiplied. The push-pull is the thesis.
- **Robotics & space adjacents** — unitree (5,500 humanoids shipped, STAR IPO
  filed), figure-ai, RKLB, ASTS, LUNR, PL, U (Gavin Baker's world-model bet).
- **Flow vehicles** — IGV (the software-bottom Wyckoff case), IBIT, DRAM,
  SMH/SOXL/SOXX, EWY, MAGS, XLE: where FX Evolution's dark-pool record prints
  concentrated; useful as regime gauges more than positions.

## The bear ledger

Standing shorts and structural warnings the dossiers must answer to: Burry
(NVDA, PLTR, MU, TSLA, NBIS, semis via SOXS), Buffett's record ~$397B cash,
Grantham on SPCX, and FX Evolution's recurring evidence class: record dark-pool
prints clustering at tops before 20–50% drawdowns in the hardware names.

**Correction — Aschenbrenner's book is not standing.** Earlier versions of this
ledger carried his ~$8–9B short book (SMH, NVDA, ASML, ORCL, INTC, AVGO, GLW;
MU collared) and his longs (anthropic, CRWV, BE, SKYN, IREN) as live
positioning. Situational Awareness was liquidated over 20 days in
late July–early August 2026 — 4x levered on the memory/AI-infrastructure trade,
down 67% in a month, its book sold to Citadel at 40–80 cents on the
dollar.[^limitless-topics] The final 13F, filed after the fund ceased to exist,
shows a long-only book: SanDisk 28.5%, Micron 28%, Bloom Energy 9.5%, plus
TSMC, Nebius and neoclouds — the short leg is gone entirely.[^limitless-topics]
Treat every pre-August claim in the ledger attributed to Aschenbrenner as
historical positioning, not a current signal. The channels' reading is that the
direction was right and the construction was wrong: Citadel is reported up
~2.5x on the purchased book within weeks.[^limitless-topics]

## Since the last scoring pass

The ninth mining pass (eight episodes, 2026-08-17 to 08-20) did not reorder the
board, but it changed three things a dossier would need to carry.[^fx-evolution-topics][^limitless-topics][^david-carbutt-topics]

- **The bear ledger lost its most cited short book.** See the correction below:
  Situational Awareness was liquidated and its final 13F is long-only.[^limitless-topics]
- **13F season made Alphabet the consensus long.** Berkshire under Greg Abel
  made Alphabet its largest add of the quarter at $17B, and across the filings
  the hosts surveyed, Alphabet was the most-added name by a clear margin,
  followed by Amazon, TSMC and SpaceX. Almost no fund held Nvidia itself —
  Gerstner (~$1.9–2B) the conspicuous exception. Gavin Baker carries $2.3B of
  QQQ puts as index insurance.[^limitless-topics]
- **The financing story moved from equity to the Treasury market.** FX Evolution
  now frames AI capex as a bond-market event: ~$1.5T of new US issuance with
  ~$200B from big tech (+36% YoY), AI-related issuance equal to 25% of net
  Treasury sales to private investors, long yields at post-2007 highs, and the
  US Treasury doubling its long-dated buyback ceiling from $2B to $4B. Anthropic
  is reported at a ~$65B annualized run rate with an IPO window from October —
  the channel's standing blow-off-top trigger.[^fx-evolution-topics][^david-carbutt-topics]

Two names below the board earned a second look: **SNDK**, which was 28.5% of
Aschenbrenner's final book and whose high-bandwidth flash is reported backlogged
into end-2027, and **SPCX**, which Cathie Wood bought three times below its IPO
price through the 6 August lockup tranche.[^limitless-topics][^david-carbutt-topics]

## The tenth pass: August 16 – September 4

The tenth mining pass (26 episodes, slice 10) covers the three weeks through
September 4 and moves five things a dossier would need to
carry.[^fx-evolution-topics][^limitless-topics][^david-carbutt-topics]

- **The financing story got a mechanism: chip-lease securitization.** Six asset
  managers (Goldman, BlackRock, Blackstone, KKR, Apollo, Brookfield) signed
  MOUs on August 10 to mobilize $500B+ of pension/insurance/sovereign capital
  into AI-infrastructure lending; Bloomberg counts ~$70B of unbooked
  residual-value promises ("phantom leverage"), Meta's off-balance-sheet
  data-center commitments are reported near $628B, S&P has started treating
  residual-value guarantees as debt, and CME/ICE GPU-rental futures (H100,
  B200) are targeted for October 5 pending the CFTC. Watch-signal named on
  air: whether the next jumbo deal (a >$60B Broadcom follow-on is in talks)
  prices better or worse than AI XP V's $24B senior at 5.75% / $4.5B junior
  at 8.5%.[^david-carbutt-topics]
- **The canary file has a second bird.** Broadcom's CDS widened more than
  Oracle's or SPCX's in August, BofA cut a debt rating citing AI XP V, and the
  stock sits ~25% below its June 3 high despite 48% revenue growth — while
  Oracle's debt-risk pricing is at post-GFC highs. AVGO joins ORCL as
  credit-side tripwires.[^david-carbutt-topics][^fx-evolution-topics]
- **The rates tripwire actually fired.** The US Treasury doubled long-dated
  buybacks $2B→$4B on August 20 with long yields at post-2007 highs, the
  market re-tested the defended level within 24 hours, and the intervention's
  effect had fully reversed by the following Friday. Credit spreads stayed
  complacent (BofA HY OAS near 1997 lows) — the spreads gate hasn't opened,
  but the intervention regime is a new dashboard item.[^fx-evolution-topics]
- **Anthropic's IPO went from window to countdown.** ~$65B annualized run
  rate told to investors in July, a confidential filing, a reported ~$1T
  valuation on the May $65B round, a >$30T addressable-market pitch to IPO
  investors, and a reported post-Labor-Day listing — with the $35B TPU SPV
  structured, per the coverage, to keep debt out of the
  prospectus.[^fx-evolution-topics][^david-carbutt-topics]
- **Hardware verdict split: sector broke, Nvidia didn't.** FX Evolution now
  calls the semis-vs-SPY ratio flipped to underperformance ("a hardware-sector
  peak" question), yet Nvidia printed ~$100B quarterly revenue +100% YoY with
  zero China sales and raised 2028 guidance — the sector de-rated around a
  name still beating. Memory re-tightened again (Musk: "limiting factor
  currently is memory"; NAND contracts +70–75% in a quarter; spot ~9x in a
  year), and new mania prints arrived (Unitree's listing 5,500x
  oversubscribed, +542% day one).[^fx-evolution-topics][^limitless-topics][^david-carbutt-topics]

Names earning a look from this pass: **AVGO** (promoted to the canary file),
**XSW/CRM** (software absorbing the flows leaving semis — CRM +22.5% on the
Claude integration, XSW near all-time highs), **stripe** (bought OpenRouter for
$7B+; hosts call it "the last large company yet to file an S-1"), and
**unitree** (the wave's purest hype print, 40–60% of robots historically sold
for research). Burry's book went dark: his ~4-year PLTR/NVDA puts are now held
personally after closing his fund — no more 13F
visibility.[^limitless-topics][^david-carbutt-topics]

## Dossier queue

Proposed first dossiers, chosen for coverage depth × open controversy: NVDA,
TSLA, MU, SKYN, SNDK, SPCX, PLTR, CRWV, BE, ORCL (as the canary file, now
paired with AVGO) — with GOOGL and NBIS as next-up. Each dossier will carry the claims ledger extract,
a technicals section, a fundamentals section, and a dated judgment trail.

## Related topics

- [The Debt-Fueled Bull (2026)](../../theses/topics/debt-fueled-bull-mid-2026.md)
- [The AI Hardware Cycle (2026)](../../theses/topics/ai-hardware-cycle-2026.md)
- [The AI IPO Wave (2026)](../../theses/topics/ai-ipo-wave-2026.md)
- [Where AI Value Accrues](../../theses/topics/where-ai-value-accrues.md)
- [The Capex Waterfall (2026)](../../theses/topics/capex-waterfall-2026.md)
- [Compute as Collateral](../../theses/topics/compute-as-collateral-2026.md)

[^fx-evolution-topics]: FX Evolution — 139 curated 2026 episodes, [fx-evolution bundle](../../fx-evolution/topics/index.md).
[^limitless-topics]: Limitless FM — 115 curated 2026 episodes, [limitless bundle](../../limitless/topics/index.md).
[^david-carbutt-topics]: David Carbutt — 166 curated 2026 episodes, [david-carbutt bundle](../../david-carbutt/topics/index.md).
[^claims-ledger]: Machine-readable ledger of all 1,741 mined records: [security-claims-2026.jsonl](../references/raw/security-claims-2026.jsonl).
