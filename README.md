# Private Portfolio & Trade Ledger

Strictly private Git repository paired with `ai_augmented_investing` (git-ignored by the parent repo).

## Files
- `holdings.yaml` — Current multi-broker share counts, average cost basis, and cash reserves (including external emergency buffer).
- `transactions.yaml` — Append-only trade ledger (shares, price, fees, NBP D-1 FX rates, PLN amounts) for FIFO / PIT-38 tax tracking.
- `reports/` — Private benchmark reports vs. `BRK.B` (`benchmark_YYYY-MM-DD.md`).
