# Wiki Update Log

## 2026-09-05
* **Mining pass 11 (slice 10)**: Three parallel agents mined the 26 episodes
  published 2026-08-16..09-04 (fx-evolution 11, david-carbutt 8, limitless 7)
  into `references/raw/security-claims-2026.jsonl` — 182 new records after
  in-episode dedupe. Ledger now holds 1,741 records across 234 distinct
  securities and 430 episodes. Ten tickers new to the ledger: APO, ARKG, BX,
  HYG, TQQQ, UAL, WOLF, XSW, huggingface, world-labs. Normalizations applied:
  post-IPO SpaceX records → SPCX, 005930.KS → SSNLF, 000660.KS → SKYN;
  unitree records now carry `venue: public` post-listing (pre-IPO records
  unchanged).
* **Watchlist update**: Added "The tenth pass: August 16 – September 4" —
  chip-lease securitization ($500B MOU, phantom leverage, GPU futures),
  Broadcom promoted to the canary file beside Oracle, the Treasury's failed
  buyback intervention, Anthropic's post-Labor-Day IPO countdown, and the
  split hardware verdict (SMH/SPY flip confirmed vs Nvidia's ex-China
  blowout). New looks: AVGO, XSW/CRM, stripe, unitree; Burry's book noted as
  gone dark (personal puts, no 13F visibility). Board still not rescored.
* **Board rescore**: Re-ran the scored board against the full 1,741-record
  ledger (all ten passes). Alphabet took #5 from pre-IPO SpaceX; CRM, GLD,
  SPY, BRK.B, and TLT entered the top 40 (TLT on the August Treasury arc
  alone, 11/13 bearish); QQQ and SMH now read as the channels' short book;
  ASML, BMNR, PANW, XLE, and cerebras slipped just below the cut.

## 2026-08-17
* **Initialization**: Established the research bundle.
* **Mining pass**: Eight parallel agents read all 420 curated 2026 episode
  topics (fx-evolution 139, limitless 115, david-carbutt 166) and extracted
  1,402 attributed security claims covering 196 distinct securities. Full
  ledger preserved at `references/raw/security-claims-2026.jsonl`.
* **Watchlist**: Added `watchlist-2026` — the ranked candidate pool scored by
  mention volume x cross-channel corroboration, with stance mix, tier-1
  capsules, thematic clusters, the bear ledger, and the proposed first
  dossier queue (NVDA, TSLA, MU, SKYN, SNDK, SPCX, PLTR, CRWV, BE, ORCL).

## 2026-08-20
* **Mining pass 9**: Mined the eight episodes published 2026-08-17..08-20 into
  `references/raw/security-claims-2026.jsonl` as `slice: 8` — 132 new records
  across 75 securities (23 of them new to the ledger). Ledger now holds 1,533
  records across 218 distinct securities and 428 episodes.
* **Watchlist correction**: The bear ledger in `watchlist-2026` carried
  Aschenbrenner's ~$8-9B short book as standing positioning. Situational
  Awareness was liquidated in late July/early August 2026 (4x levered, -67% in a
  month, book sold to Citadel at 40-80c); the final 13F is long-only (SanDisk
  28.5%, Micron 28%, Bloom Energy 9.5%). Corrected in place and flagged so
  pre-August Aschenbrenner claims read as historical, not current.
* **Watchlist update**: Added a "Since the last scoring pass" section (13F
  consensus longs, the shift of AI capex into the Treasury market, SNDK and SPCX
  as names earning a second look). The scored board itself was not re-run.

## 2026-08-21
* **Mining pass 10**: Mined `fx-evolution/the-worlds-biggest-debt-markets-are-worried-8Y3DaF2A2F0` as `slice: 9` — 25 records across 25 securities. Ledger now holds 1,558 records across 223 securities and 403 episodes.
* **Ticker conventions**: Five tickers new to the ledger — GDX (gold stocks, distinguished from GLD now that gold equities and gold spot have diverged), UUP (dollar positioning), NTR, XLY, and FXI. FXI was chosen over the ledger's existing KWEB for the China read because the cited 26,000 level is Hang Seng large-cap, which KWEB (China internet ADRs) does not track; both tickers now coexist as genuinely different exposures.

