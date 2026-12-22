# 2026-12-22

Tuesday run, live mode (gate open: 10 dry-run cycles). Proposals from Phase A 2026-12-21. **1 order placed: MRVL sold in full.**

## Loss-limit check
- Today realized +$1.65 (+0.22%), week realized -$9.40 (-1.23%) — within limits, entries not halted.

## Held positions
- **MRVL** — trailing stop **triggered, sold**. Price $161.34 was 8.8% below the $176.92 high (since 12-01), past the 7% fallback stop. Still +6.7% vs avg cost $151.18. No new take-profit tier, no conviction trim.
- **V** — +3.1% vs avg cost $423.88, stop not computed (gain). No take-profit tier, no conviction trim — holding.

## Needs a decision: which stop applies to MRVL-type positions
- PHASE_B_TASK.md skips the price-history pull when a position is above average cost, which forces the 7% fallback stop. risk_rules.json reserves that fallback for missing history.
- With the history, the volatility stop would have been 12.65% and MRVL would **not** have been sold. The task file was followed as written, as on 10-07.

## Candidates
- **V** (top-up, low) — rejected: wash-sale guard (loss sale 11-23).
- **MRVL** (top-up, low) — rejected: stop-loss fired this cycle.
- No new-entry candidates. 7 "avoid" names not processed.

## Orders placed
- **MRVL** sell, 0.155902 shares filled at $161.775 (~$25.22), realized +$1.65.

Account: $505.80 total, $492.73 cash, 1 position.
