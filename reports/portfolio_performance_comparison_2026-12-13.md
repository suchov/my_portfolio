# Portfolio Performance & Benchmark Comparison (BRK.B)

**Date:** December 13, 2026  
**Author:** Artem Sychov  
**Repository:** [ai_augmented_investing](file:///Users/artemsychov/projects/ai_augmented_investing) (Private report in `my_portfolio/reports/`)  
**Reporting Currency:** USD ($) & PLN (zł) *(Implied USD/PLN ≈ 4.1350 from T212 BRK.B valuation; up from 3.9125 on Nov 5)*  
**Previous Snapshot:** [portfolio_performance_comparison_2026-11-05.md](../portfolio_performance_comparison_2026-11-05.md)

---

## 1. Executive Summary

Between November 5 and December 13, 2026, you executed a major **portfolio cleanup and high-conviction reallocation** on Trading 212:

1. **Full Liquidation of All 5 Speculative Microcaps (Tax-Loss Harvest on Nov 20, 2026):** Exited **SSTK**, **PAAI**, **BTMD**, **SIGA**, and **GRSD** in a single session, realizing **-$2,868.48** in total losses (**-$2,071.44** across SSTK/PAAI/BTMD/SIGA, plus **-$797.04** on GRSD). This fully offsets your earlier 2026 realized gains (**+$2,508.62**), bringing 2026 net realized P&L in USD terms to **-$359.86** ahead of Polish PIT-38 filing (exact PLN result subject to NBP D-1 FX rates).
2. **Capital Deployed into High-Conviction Satellites:**
   - **Adyen (`ADYEN`):** Opened position on Trading 212 on **17 Nov 2026** — **3 shares @ €847.90** (€2,543.70 total). *(Note: `transactions.yaml` also references a 6-share Nov 20 tranche at €809.92; that tranche is not in Trading 212 Invest and should be verified against IBKR/other brokers.)*
   - **Admiral Group (`ADM`):** Added **20 shares @ £38.68** on **19 Nov 2026** (£777.47 incl. £3.87 UK Stamp Duty), bringing total T212 exposure to **35.65148297 shares** (32 direct + 3.65148297 via 40 Spend & Invest auto-buys, blended avg **£34.983**).
   - **American Express (`AXP`):** Added **2 shares @ $312.80** on **19 Nov 2026** ($625.60), bringing total T212 holding to **3 shares** (avg **$309.10**).
3. **Strong Trading 212 Performance Despite BRK.B Pullback:** Trading 212 account value grew to **zł 489,914.37** (vs. zł 470,258.78 on Nov 5), with **+25.3% YTD**, **+24.9% 1Y**, and **+34.7% since inception** (+zł 81,715.61 total return), while BRK.B spot eased from $582.64 to **$561.50** (+12.41% 1Y in USD).

---

## 2. Head-to-Head Comparison: Trading 212 vs. BRK.B

| Time Horizon | Trading 212 Return (PLN) | Trading 212 Profit (PLN) | BRK.B Benchmark (Spot USD) | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **1 Week** | **+2.4%** | +zł 12,222.63 | — | Strong weekly rebound |
| **1 Month** | **+1.6%** | +zł 8,025.46 | ~-3.63% *(since Nov 5)* | FX tailwind (USD/PLN 3.91 → 4.14) + satellites |
| **3 Months** | **+17.0%** | +zł 67,075.48 | — | Solid momentum |
| **YTD (2026)** | **+25.3%** | +zł 88,379.04 | — | Up from +24.1% on Nov 5 |
| **1 Year (1Y)** | **+24.9%** | +zł 86,729.85 | **+12.41%** *(+$61.98)* | **+12.49 pp ahead in PLN vs. BRK.B USD** |
| **Since Inception (MAX)** | **+34.7%** | +zł 81,715.61 | +10.83% *(vs. T212 $506.64 cost)* | Up from +33.8% on Nov 5 |

*Note: Trading 212 returns are in PLN (incorporating equities, FX moves, and cash interest). IBKR, Freedom Finance, and eToro were not refreshed in this Dec 13 session — see Section 6 for last-verified Nov 5 balances.*

---

## 3. Trading 212 Account Breakdown (`app.trading212.com` — Live as of Dec 13, 2026)

* **Total Account Value:** **zł 489,914.37** (~$118,480 USD @ 4.1350)
* **Net Deposits:** **zł 408,198.76** *(up +zł 14,741.54 from Nov 5; includes $7,900 bank transfer ~2 Dec)*
* **Total Return (All-Time):** **+zł 81,715.61 (+34.7%)**
* **Realised Profit/Loss (All-Time Orders):** **+zł 6,553.45**
* **Invested Equities:** **zł 400,220.18** *(12 active companies; 0 speculative microcaps remaining)*
* **Cash Balance (Main Pot):** **zł 82,131.19** *(plus ~zł 7,563.00 in spending pot / secondary balances)*

### Active Holdings Breakdown (Verified Live Dec 13, 2026)

| Ticker | Company | Shares | Avg Cost | Market Value (PLN) | Unrealized Return (PLN) | Return % | Change vs. Nov 5 |
| :--- | :--- | ---: | :--- | ---: | ---: | ---: | :--- |
| **BRK.B** | Berkshire Hathaway (Class B) | 144 | $506.64 (zł 1,895.87) | zł 334,339.56 | +zł 61,333.85 | **+22.47%** | Unchanged (144 sh) |
| **ADBE** | Adobe | 19 | — | zł 16,319.52 | -zł 1,462.19 | **-8.22%** | Unchanged (19 sh) |
| **ADYEN** | Adyen | 3 | €847.90 (zł 3,732.80) | zł 10,830.26 | -zł 368.12 | **-3.29%** | **NEW** (bought 17 Nov) |
| **HRMY** | Harmony Biosciences | 65 | — | zł 9,248.55 | +zł 719.41 | **+8.43%** | Unchanged (65 sh) |
| **ADM** | Admiral Group *(Direct)* | 32 | £34.983 *(blended)* | zł 6,818.08 | +zł 1,030.67 | **+17.81%** | **+20 sh** (19 Nov) |
| **ADM** | *Admiral Group Spend & Invest Pie* | 3.65148297 | £34.983 *(blended)* | zł 782.57 | +zł 117.61 | **+17.81%** | Auto-buys through 4 Dec |
| **GDDY** | GoDaddy | 10 | — | zł 4,259.05 | +zł 1,207.08 | **+39.55%** | Unchanged (10 sh) |
| **CROX** | Crocs | 6 | — | zł 3,814.79 | +zł 2,054.48 | **+116.71%** | Unchanged (6 sh) |
| **AXP** | American Express | 3 | $309.10 (zł 1,228.38) | zł 3,748.67 | +zł 63.54 | **+1.72%** | **+2 sh** (19 Nov) |
| **IT** | Gartner | 4 | — | zł 2,960.49 | +zł 981.48 | **+49.59%** | Unchanged (4 sh) |
| **CSGP** | CoStar Group | 20 | — | zł 2,687.75 | +zł 571.34 | **+27.00%** | Unchanged (20 sh) |
| **INTU** | Intuit | 2 | — | zł 2,302.04 | +zł 305.51 | **+15.30%** | Unchanged (2 sh) |
| **RMNI** | Rimini Street | 100 | — | zł 2,108.85 | +zł 497.85 | **+30.90%** | Unchanged (100 sh) |
| **Total Invested** | **12 active positions** | — | — | **zł 400,220.18** | — | — | **5 microcaps liquidated** |

---

## 4. Complete Buy Ledger Verified on Trading 212 (`AXP`, `ADYEN`, `ADM`)

### 4.1. American Express (`AXP`) — 3 shares total (avg $309.10)
| Date & Time | Type | Shares | Fill Price | Fees | Total Paid | Order ID |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| 2026-09-24 06:22 | Limit Buy | 1 | $301.70 | $0.00 | **$301.70** | `EO57812171181` |
| 2026-11-19 16:29 | Limit Buy | 2 | $312.80 | $0.00 | **$625.60** | `EO60655629726` |
| **Total** | — | **3** | **$309.10 avg** | **$0.00** | **$927.30** | — |

### 4.2. Adyen (`ADYEN`) — 3 shares on Trading 212 (avg €847.90)
| Date & Time | Type | Shares | Fill Price | Fees | Total Paid | Order ID |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| 2026-11-17 16:46 | Limit Buy *(limit €848.00)* | 3 | €847.90 | €0.00 | **€2,543.70** | `EO60553013874` |

> **Reconciliation Note:** Prior notes logged this tranche as `2026-11-18` @ `€848.00` (the limit price) and also referenced a 6-share add on `2026-11-20` @ `€809.92` (`€4,859.52`). Trading 212 only contains the 3-share fill on **2026-11-17 @ €847.90**; confirm which broker holds the 6-share Nov 20 tranche.

### 4.3. Admiral Group (`ADM`) — 35.65148297 shares total (avg £34.983 / p3,498.3)

**Manual Lump-Sum Buys (32 shares — Direct Holding):**
| Date & Time | Type | Shares | Fill Price | Fees / Tax | FX / Wallet | Total Paid | Order ID |
| :--- | :--- | ---: | ---: | :--- | :--- | ---: | :--- |
| 2026-01-27 09:59 | Limit Buy | 10 | £26.44 (p2,644) | Stamp Duty zł 6.41 + FX zł 1.92 | zł 1 = p20.6118 | **zł 1,291.09** | `EO45700566024` |
| 2026-09-25 09:01 | Limit Buy | 2 | £36.48 (p3,648) | Stamp Duty £0.36 | GBP wallet | **£73.32** | `EO57857540914` |
| 2026-11-19 16:01 | Limit Buy | 20 | £38.68 (p3,868) | Stamp Duty £3.87 | GBP wallet | **£777.47** | `EO60655616076` |

**Spend & Invest Auto-Buys (3.65148297 shares across 40 fills):**
* **Period:** `2026-08-03` – `2026-12-04`
* **Fills:** 40 fractional PLN auto-buys totaling **zł 707.19** → **3.65148297 shares** (current pie value **zł 782.57**, **+17.81%**).

---

## 5. Complete 2026 Closed Positions & Tax-Loss Harvest Ledger

### 5.1. New Exits Since Nov 5 (Loss Liquidation Batch — Nov 20, 2026 on Trading 212)

| Asset | Original Buys (Cost Basis) | Sale Date & Time | Shares | Fill Price | Proceeds | Cost Basis | Realised P&L ($) | Return | Order ID |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **SIGA** | 13 Oct 2025 (50 sh, $414.00) + 2 Dec 2025 (100 sh, $596.00) | 2026-11-20 18:24 | 150 | $2.44 | $366.00 | $1,010.00 | **-$644.00** | -63.76% | `EO60713912646` |
| **SSTK** | 13 Oct 2025 (20 sh, $437.00) + 20 Nov 2025 (20 sh, $400.00) | 2026-11-20 18:28 | 40 | $2.47 | $98.80 | $837.00 | **-$738.20** | -88.20% | `EO60713913721` |
| **BTMD** | 13 Oct 2025 (150 sh, $430.50) | 2026-11-20 19:06 & 19:09 *(2 fills: 106.9 @ $0.8151, 43.1 @ $0.8197)* | 150 | $0.8164 avg | $122.46 | $430.50 | **-$308.04** | -71.55% | `EO60713923669` |
| **PAAI** | 13 Oct 2025 (90 sh, $419.67) | 2026-11-20 19:10 | 90 | $0.4274 | $38.47 | $419.67 | **-$381.20** | -90.83% | `EO60713923765` |
| **Subtotal (4 requested)** | — | **2026-11-20** | — | — | **$625.73** | **$2,697.17** | **-$2,071.44** | **-76.80%** | — |
| **GRSD** *(same batch)* | 13 Oct 2025 (60 sh, $453.60) + 19 Nov 2025 (86 sh, $403.34) | 2026-11-20 18:53 | 146 | $0.4103 | $59.90 | $856.94 | **-$797.04** | -93.01% | `EO60713912770` |
| **Total Nov 20 Loss Batch (All 5)** | — | **2026-11-20** | — | — | **$685.63** | **$3,554.11** | **-$2,868.48** | **-80.71%** | — |

### 5.2. Full-Year 2026 Realized P&L Summary (All 10 Exits)

| Category | Exits | Proceeds ($) | Cost Basis ($) | Realized P&L ($) | Return % |
| :--- | :--- | ---: | ---: | ---: | ---: |
| **Profitable Exits (Jun–Nov 4)** | PLTK (+$173.00), JILL (+$3.24), ANF (+$974.46), UHS (+$226.76), eToro BRK.B (+$1,131.16) | $13,430.96 | $10,922.34 | **+$2,508.62** | +22.97% |
| **Loss-Harvest Exits (Nov 20)** | SIGA (-$644.00), SSTK (-$738.20), GRSD (-$797.04), BTMD (-$308.04), PAAI (-$381.20) | $685.63 | $3,554.11 | **-$2,868.48** | -80.71% |
| **Net 2026 Realized Total** | **10 closed positions (5 wins / 5 losses)** | **$14,116.59** | **$14,476.45** | **-$359.86** | **-2.49%** |

* **PIT-38 Tax Impact (19% Polish Capital Gains Tax):** Before the Nov 20 harvest, 2026 realized gains carried ~$476.64 in estimated Belka tax liability. Liquidating the 5 underwater microcaps wipes out the 2026 realized gain in USD terms (leaving a small ~$360 net loss carryforward; verify exact PLN figures with NBP D-1 FX rates per buy/sell lot for PIT-38).*

---

## 6. Global Multi-Broker Snapshot (BRK.B & Other Accounts)

* **Global BRK.B Active Holdings (330 shares @ $561.50 spot):**
  * **Trading 212 (144 sh):** $80,856.00 / **zł 334,339.56** *(verified live Dec 13)*
  * **Freedom Finance (125 sh):** ~$70,187.50 *(share count per Nov 5 snapshot)*
  * **Interactive Brokers `U3527765` (61 sh):** ~$34,251.50 *(share count per Nov 5 snapshot; also holds 10 WAGN + $285.75 cash as of Nov 5)*
  * **Active BRK.B Total (330 sh):** **$185,295.00 USD** (~**zł 766,195 PLN** @ 4.1350)
* **eToro (per Nov 5 snapshot — refresh pending):** $6,198.63 cash + 2 JPM + 12 III.L.

---

## 7. Action Items / Open Reconciliation Checks

1. **Verify the other 6 ADYEN shares:** Confirm whether the `2026-11-20` 6-share ADYEN buy (€809.92) was executed on IBKR, Freedom Finance, or eToro, and update [holdings.yaml](../holdings.yaml) and [transactions.yaml](../transactions.yaml).
2. **PIT-38 Exact PLN Calculation:** Populate `nbp_d1_fx_rate` and `amount_pln` in [transactions.yaml](../transactions.yaml) for all 10 closed 2026 positions (including the 2025 buy dates for SSTK, PAAI, BTMD, SIGA, and GRSD) before tax filing.
3. **Refresh Non-T212 Brokers:** Pull updated Dec balances for IBKR (`U3527765`), Freedom Finance, and eToro when ready for a full cross-broker net-worth roll-up.
