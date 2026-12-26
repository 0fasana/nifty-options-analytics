# Option Pricing & Greeks Analysis Suite (`NIFTY_BSM_Option_Greeks_Analysis.ipynb`)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/0fasana/bsm/blob/main/NIFTY_BSM_Option_Greeks_Analysis.ipynb)

A Python/Colab quantitative derivatives notebook implementing an analytical **Black-Scholes-Merton (BSM)** pricing engine, a **Newton-Raphson Implied Volatility (IV)** solver, synthetic option-chain verification, and **NSE NIFTY 50** option-chain Greeks analysis.

## Overview

The notebook is structured into three core components:

1. **Core Quantitative Engine (`BlackScholesModel` & `implied_volatility`)**: Analytical European call/put pricing and first/second-order sensitivities (**Delta**, **Gamma**, **Vega**, **Theta**), paired with an iterative IV solver.
2. **Part 1 — Simulated Option Chain & Verification**: Pulls the latest `RELIANCE.NS` spot price via `yfinance`, builds a synthetic call ladder around the ATM strike (`±5` steps of `20`), round-trips IV and Greeks, renders a gradient-styled table, and plots **Delta** and **Gamma** vs. strike.
3. **Part 2 — NIFTY Option Chain Snapshot (`15-Dec-2026`)**: Loads a local `nifty_option_chain.csv` export, resolves `^NSEI` spot price (with offline fallback), cleans NSE-style call/put columns (`LTP`, `VOLUME`, `OI`, `IV` and `.1` counterparts), filters ATM contracts within `±10%` of spot, displays styled call/put tables, and generates a 2×2 Greeks dashboard.

## Repository Structure

```text
0fasana/bsm/
├── NIFTY_BSM_Option_Greeks_Analysis.ipynb
├── nifty_option_chain.csv   # Required for Part 2 (place in working/Colab directory)
└── README.md
```

## Quick Start

### Option A: Google Colab (Recommended)
1. Click the **Open In Colab** badge above.
2. Run the setup and engine cells.
3. For **Part 2**, upload `nifty_option_chain.csv` to the Colab workspace root (`/content/nifty_option_chain.csv`) before executing the snapshot cell.

### Option B: Local Jupyter Environment
```bash
pip install yfinance scipy pandas numpy matplotlib
jupyter notebook NIFTY_BSM_Option_Greeks_Analysis.ipynb
```

## Methodology & Conventions

* **Model**: European Black-Scholes-Merton (no discrete dividend yield parameter in the class constructor).
* **Numerical Safeguards**: Time to expiry `T` and volatility `sigma` are floored at `1e-5` inside `BlackScholesModel` to prevent division-by-zero errors.
* **Greek Scaling**:
  * **Delta**: `N(d1)` for calls, `N(d1) - 1` for puts.
  * **Gamma**: `n(d1) / (S * sigma * sqrt(T))`.
  * **Vega**: Standardized per **1% (0.01)** move in IV (`raw_vega / 100.0`).
  * **Theta**: Standardized as **daily decay** (`/ 365.0`).
* **IV Solver**: Newton-Raphson starting at `sigma = 0.25` (up to `100` iterations, tolerance `1e-5`, scaling standardized Vega back to raw units).
* **Reference Parameters in Notebook**:
  * Part 1 (`RELIANCE.NS`): `T = 15/365`, `r = 6.50%`, synthetic `sigma = 0.18`.
  * Part 2 (`^NSEI` / `nifty_option_chain.csv`): Expiry `2026-12-15` (with a `10`-day fallback if `days_left <= 0`), `r = 6.75%`, fallback spot `25921.80`.

## Input CSV Expectations (Part 2)

`nifty_option_chain.csv` is parsed with `skiprows=1` (falling back to standard header parsing) and expects:

* A strike column matching `strike` / `strike price` (fallback: index `11`).
* **Calls**: `LTP`, `VOLUME`, `OI`, `IV` (in percentage points, divided by `100`).
* **Puts**: `LTP.1`, `VOLUME.1`, `OI.1`, `IV.1` (in percentage points, divided by `100`).
* Inactive rows with `lastPrice <= 0` are filtered out; missing/`-` values coerce to `0.0`.

## Outputs

* **Part 1**: Reference spot printout, styled simulation DataFrame (`IV`, `Delta`, `Gamma`, `Vega`), and side-by-side Delta/Gamma curves.
* **Part 2**: Spot/maturity status log, ATM `±10%` Call & Put Greeks tables (up to 10 rows each), and a 4-panel chart (`Delta`, `Gamma`, `Vega`, `Theta_Daily` for `NIFTY 50 Expiry Greeks Analysis Suite (Dec 15, 2026)`).

## Known Limitations & Next Improvements

* **Duplicate Class Definition**: Part 2 re-declares `BlackScholesModel` so it can run standalone; extracting shared code into a `.py` module would keep the notebook DRY.
* **Unused IV Solver in Part 2**: `implied_volatility()` is defined in the core engine, while Part 2 relies directly on CSV `market_iv` (defaulting to `0.15` when `0`).
* **Expired Snapshot Handling**: Running Part 2 after `2026-12-15` triggers the `days_left = 10` fallback rather than computing exact intraday/calendar TTE from a snapshot timestamp.
* **Reproducibility**: Synthetic `volume` and `openInterest` in Part 1 are unseeded; adding `np.random.default_rng(...)` makes runs deterministic.

## Disclaimer

This project is for educational, research, and quantitative modeling purposes only and does not constitute financial or trading advice.
