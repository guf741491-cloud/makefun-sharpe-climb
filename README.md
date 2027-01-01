# Sharpe-ratio climb desk entry — 31 Dec 2026 round

Entry for the make.fun sharpe-climb campaign round opened 31 December 2026,
closing 7 January 2027 20:00 Asia/Shanghai. The entry is DESK.json naming
the campaign; the strategy change is submitted on the desk / as a pull
request against makedotfun/sharpe-climb.

## Prepared change (v2, 1 Jan 2027)

- `strategy/index.js`: ANCHOR_W 0.35 -> 0.65, PRIM_MOM 0.06 -> 0.15,
  RAW_HEAD_W 0.5 -> 0.8
- `strategy/joint-book.js`: REFERENCE 55 -> 80
- `strategy/execution.js`: BAND 1.4 -> 4.0

Rationale: the anchor sleeve is the steadier of the two sleeves on the
public samples, a book held closer to the reference trades less for the
same opinion, and a wider no-trade band stops paying costs on small
repricing moves.

## Local backtest transcript (public samples, in-sample)

Command: `node tools/backtest.mjs --head ../sharpe-climb/strategy --json`
(32 public sample paths, official engine and paired test)

- Candidate Sharpe 6.997, head Sharpe 6.700, delta +0.296 (SE 0.084)
- Positive on both 16-path halves (+0.289 / +0.316)
- Delta at double costs +0.368, turnover 0.96x head, mean gross 0.556
- Exposure floors pass, peek ic 0.009, deterministic

Honest note: the sample delta is still below the 0.335 margin and was
selected from parameter sweeps on these in-sample paths, so the formal
256-path check is not guaranteed; the change is submitted as a serious,
backtested improvement attempt, not a placeholder entry. This supersedes
the v1 candidate (delta +0.170) prepared on 31 Dec 2026.
