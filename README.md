# Fukuro (梟)

A systematic, long-only US equity pipeline written in C# on .NET, built on [Alpha Vantage](https://www.alphavantage.co/) data. Macro regime scoring gates exposure, a ROIC and margin-stability moat screen selects holdings, and inverse-volatility weighting sizes them. Built for low drawdown with point-in-time backtesting.

> **Status:** Design / pre-alpha. This document describes the intended system. Interfaces, thresholds and commands will change.

> **Disclaimer:** This project is for research and educational purposes only. It is not investment advice and is not a recommendation to buy or sell any security. Backtested results are hypothetical, and past performance does not guarantee future results. You are solely responsible for your own investment decisions.

---

## Table of Contents

- [Overview](#overview)
- [Strategy at a Glance](#strategy-at-a-glance)
- [Methodology](#methodology)
- [Data Sources](#data-sources)
- [Design Principles](#design-principles)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Validation and Backtesting](#validation-and-backtesting)
- [Roadmap](#roadmap)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Fukuro is a rules-based pipeline with no discretionary steps. It answers three questions on a fixed schedule:

1. **How much equity risk should we hold?** A macro regime score sets gross exposure between 20% and 100%.
2. **What should we own?** A quality screen selects companies with persistently high returns on capital and stable margins.
3. **How much of each?** Inverse-volatility weights with name and sector caps size positions. The residual sits in a T-bill ETF.

The goal is strong risk-adjusted returns (Sharpe and Sortino) and shallow drawdowns, not maximum raw return. Whether it achieves that is an empirical question answered only by out-of-sample testing.

## Strategy at a Glance

| Layer | Purpose | Inputs | Cadence |
|---|---|---|---|
| **0. Universe** | Liquid US common stocks | `LISTING_STATUS`, `OVERVIEW`, daily adjusted prices | Quarterly |
| **1. Macro regime** | Scale equity exposure | Treasury yields, fed funds rate, unemployment, real GDP, S&P 500, VIX | Monthly |
| **2. Moat quality** | Select durable franchises | Income statement, balance sheet, cash flow, shares outstanding | Quarterly |
| **3. Valuation and revisions** | Avoid overpaying and deteriorating estimates | `OVERVIEW`, `EARNINGS` | Quarterly |
| **4. Trend and momentum** | Avoid broken charts | Daily adjusted prices | Monthly |
| **5. Construction** | Size positions | Realized volatility, sector data | Monthly |
| **6. Risk overlay** | Limit drawdown | Prices, ATR | Daily check |

## Methodology

### Layer 1: Macro Regime

Each signal scores 1 if true and 0 if false.

| # | Signal | Rule |
|---|---|---|
| 1 | Trend | S&P 500 close is above its 200-day SMA |
| 2 | Volatility | VIX close is below 25 |
| 3 | Curve | 10-year minus 3-month Treasury spread is above 0 |
| 4 | Labor | Sahm indicator is below 0.5 pp |
| 5 | Policy | 6-month change in the fed funds rate is at most +0.50 pp |

The regime score is $R_t = \sum_{k=1}^{5} s_k$.

| $R_t$ | 5 | 4 | 3 | 2 | ≤ 1 |
|---|---|---|---|---|---|
| **Equity exposure $E_t$** | 100% | 100% | 70% | 40% | 20% |

Two further rules apply. Two consecutive negative quarters of real GDP cap exposure at 50%. Exposure increases require one month of confirmation, while decreases apply immediately.

### Layer 2: Moat Quality

**Hard filters** use trailing five-year data:

- ROIC above 12% in every year, where $ROIC = \dfrac{EBIT\,(1-t)}{Equity + Debt - Cash}$ and $t$ is clipped to [0, 30%]
- Gross margin above 30%, or above the sector median
- Free cash flow positive in at least 4 of 5 years
- Net debt / EBITDA below 3 and interest coverage above 6
- Diluted share count growth below 3% per year

**Composite moat score**, using winsorized (5th/95th percentile) cross-sectional percentile ranks $p$:

$$M_i = 0.25\,p_{ROIC} + 0.15\,p_{GM} + 0.15\,p_{-\sigma(GM)} + 0.15\,p_{FCF\,margin} + 0.10\,p_{FCF/NI} + 0.10\,p_{RevCAGR} + 0.05\,p_{-dilution} + 0.05\,p_{-leverage}$$

### Layers 3 and 4: Valuation, Revisions and Trend

- Exclude the lowest FCF-yield quintile within each sector.
- Require no downward EPS estimate revision and at least 3 of the last 4 quarters with a non-negative earnings surprise.
- Require adjusted close above the 200-day SMA and positive 12-1 month momentum.

Final ranking:

$$C_i = 0.50\,M_i + 0.20\,V_i + 0.30\,Mom_i$$

### Layer 5: Portfolio Construction

- Hold the top **25** names by $C_i$.
- Weight by inverse volatility, using a blend of 60-day and 252-day realized volatility:

$$w_i^{raw}=\frac{1/\sigma_i}{\sum_j 1/\sigma_j},\qquad w_i=E_t\cdot\min(w_i^{raw},\,5\%)$$

- Cap each sector at 25% of the equity sleeve. Redistribute any excess pro rata.
- Hold the residual $1 - \sum_i w_i$ in a T-bill ETF. The portfolio is long-only and unlevered.

### Layer 6: Risk Controls

- **Exit hysteresis:** Sell only if a holding fails a hard filter or its rank falls below the 40th percentile.
- **Name stop:** Exit on a close below the 252-day high minus $3 \times ATR(14)$.
- **Circuit breaker:** If portfolio drawdown exceeds 15%, cap exposure at 50% until the S&P 500 reclaims its 200-day SMA.

## Data Sources

All market, fundamental and macro data comes from Alpha Vantage. A **Premium** API key is required for several endpoints (for example `OVERVIEW`, `TIME_SERIES_DAILY_ADJUSTED` and Major Indices). Verify function names and parameters against the [official documentation](https://www.alphavantage.co/documentation/) before use.

| Category | Endpoints |
|---|---|
| Prices | `TIME_SERIES_DAILY_ADJUSTED`, Major Indices (S&P 500, VIX) |
| Universe | `LISTING_STATUS` (active and delisted), `OVERVIEW` |
| Fundamentals | `INCOME_STATEMENT`, `BALANCE_SHEET`, `CASH_FLOW`, `SHARES_OUTSTANDING`, `EARNINGS`, `EARNINGS_CALENDAR` |
| Macro | `TREASURY_YIELD`, `FEDERAL_FUNDS_RATE`, `UNEMPLOYMENT`, `REAL_GDP`, `CPI` |
| Technical (optional) | `SMA`, `ATR` (or compute locally) |

Intentionally excluded: congressional trades, politician metadata and short-horizon news sentiment. `INSIDER_TRANSACTIONS` is an optional tie-breaker only.

## Design Principles

- **Point-in-time correctness:** Fundamentals are lagged at least 45 to 60 days after `fiscalDateEnding`. Nothing is used before it was publicly reported.
- **Survivorship awareness:** Delisted names are included in backtests, and coverage gaps are reported rather than hidden.
- **Determinism:** The same inputs and configuration always produce the same outputs. Runs are idempotent.
- **Configuration over constants:** Every threshold and weight lives in versioned configuration. There are no magic numbers in code.
- **Cost realism:** Backtests assume at least 10 bps per side.
- **Few parameters:** Every threshold is tested for sensitivity (±20%) to resist overfitting.
- **Secrets hygiene:** The API key is never committed, logged or embedded in a build.

## Architecture

> Planned structure. Subject to change.

```text
fukuro/
├── src/
│   ├── Fukuro.Core/         # Domain models, scoring math, configuration types
│   ├── Fukuro.Data/         # Alpha Vantage client, rate limiter, cache, storage
│   ├── Fukuro.Signals/      # Regime, moat, valuation and momentum calculators
│   ├── Fukuro.Portfolio/    # Selection, weighting, caps, rebalance logic
│   ├── Fukuro.Backtest/     # Walk-forward engine, costs, performance metrics
│   └── Fukuro.Cli/          # Command-line entry point
├── tests/
│   ├── Fukuro.Core.Tests/
│   ├── Fukuro.Signals.Tests/
│   └── Fukuro.Backtest.Tests/   # Includes look-ahead leakage tests
├── config/
│   └── appsettings.json
├── docs/
└── Fukuro.sln
```

Implementation notes:

- Use `decimal` for monetary values and `double` for statistical computation.
- Wrap the Alpha Vantage client behind an interface so tests can replay cached responses.
- Cache raw JSON responses on disk with fetch timestamps. Normalize them into a local store (for example SQLite) for computation.
- Apply a central rate limiter with retry and exponential backoff to every API call.

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download) (LTS) or later
- An Alpha Vantage API key, with a Premium plan for the endpoints above

### Setup

```bash
git clone https://github.com/<your-account>/fukuro.git
cd fukuro

# Provide the API key via environment variable (never commit it)
export ALPHAVANTAGE_API_KEY="<your-key>"

dotnet restore
dotnet build
dotnet test
```

On Windows PowerShell, use `$env:ALPHAVANTAGE_API_KEY = "<your-key>"`. For local development, `dotnet user-secrets` is also suitable.

### Planned Commands

```bash
dotnet run --project src/Fukuro.Cli -- ingest      # refresh cached data
dotnet run --project src/Fukuro.Cli -- signals     # compute regime and moat scores
dotnet run --project src/Fukuro.Cli -- portfolio   # produce target weights and trades
dotnet run --project src/Fukuro.Cli -- backtest    # run walk-forward backtest
```

Fukuro produces a signals and target-weights report. It does not place orders.

## Configuration

All parameters are set in `config/appsettings.json`. A sketch:

```json
{
  "Universe": { "MinPrice": 5, "MinMarketCapUsd": 2000000000, "MinMedianDollarVolumeUsd": 10000000 },
  "Regime": {
    "VixThreshold": 25,
    "SahmThresholdPp": 0.5,
    "FedFundsMaxRise6mPp": 0.5,
    "ExposureMap": { "5": 1.0, "4": 1.0, "3": 0.7, "2": 0.4, "1": 0.2, "0": 0.2 }
  },
  "Moat": { "MinRoic": 0.12, "MinGrossMargin": 0.30, "MaxNetDebtToEbitda": 3.0, "MinInterestCoverage": 6 },
  "Portfolio": { "Holdings": 25, "MaxWeight": 0.05, "MaxSectorWeight": 0.25, "ExitRankPercentile": 0.40 },
  "Risk": { "AtrMultiple": 3.0, "CircuitBreakerDrawdown": 0.15, "CircuitBreakerExposure": 0.50 },
  "Costs": { "BpsPerSide": 10 }
}
```

Threshold values are starting hypotheses, not optimized results.

## Validation and Backtesting

The backtest will report:

- Sharpe, Sortino, maximum drawdown, Calmar and turnover
- Comparison against SPY and a quality-factor benchmark
- Sensitivity analysis (±20% on each threshold)
- Walk-forward results, with no parameter selection on the full sample
- A deflated Sharpe ratio whenever many variants are tested

Automated tests will check for look-ahead leakage by confirming that no signal depends on data timestamped after the decision date.

## Roadmap

- [ ] Alpha Vantage client with rate limiting, retry and caching
- [ ] Universe construction, including delisted names
- [ ] Macro regime calculator
- [ ] Moat and valuation scoring
- [ ] Portfolio construction and risk overlay
- [ ] Walk-forward backtest engine and performance reporting
- [ ] Leakage and golden-file test suite
- [ ] CLI reports (signals, target weights, trade list)

## Known Limitations

- Alpha Vantage fundamentals may not be strictly point-in-time. Reporting lags are approximated.
- Coverage of delisted securities may be incomplete, which can bias backtests upward.
- Quality and momentum factors can underperform for extended periods.
- Regime signals are lagging and will not avoid every drawdown.
- Results depend on the data vendor and its API availability.

## Contributing

Contributions are welcome once the core design stabilizes. Please open an issue to discuss significant changes before submitting a pull request.

## License

To be determined. Add a `LICENSE` file before accepting outside contributions.
