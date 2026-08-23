# Wiki Update Log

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

