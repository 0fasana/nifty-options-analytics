# NIFTY Options Analytics and Greeks

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/0fasana/nifty-options-analytics/blob/main/NIFTY_BSM_Option_Greeks_Analysis.ipynb)
![Python](https://img.shields.io/badge/Python-3776AB) ![NumPy](https://img.shields.io/badge/NumPy-013243) ![pandas](https://img.shields.io/badge/pandas-150458) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)

Black-Scholes-Merton (BSM) pricing, implied volatility and Greeks in Python.

**The question:** what does a NIFTY option chain imply about volatility, and how sensitive are the options?

## Contents

- [What it does](#what-it-does)
- [Key results](#key-results)
- [Key visualizations](#key-visualizations)
- [Inputs](#inputs)
- [Run it](#run-it)
- [Known limitations](#known-limitations)
- [Author](#author)

## What it does

1. **Engine:** European call and put prices, Delta, Gamma, Vega and daily Theta.
2. **IV solver:** Newton-Raphson with a bisection fallback, tolerance 1e-5.
3. **Simulated test (RELIANCE):** an 11-strike call chain priced at 18% volatility. The solver recovers the input within 0.03 percentage points.
4. **NIFTY snapshot:** an NSE option chain with 118 strikes (15 Dec 2026 expiry): solved implied volatility, Greeks, volatility smile, put-call parity forward and open interest.
5. **CRR binomial tree:** European prices compared with BSM as steps increase.

## Key results

| Measure | Result |
|---|---|
| Solved IV vs NSE IV, calls within 2% of spot (20) | 0.03 points mean gap |
| Solved IV vs NSE IV, puts within 2% of spot (20) | 0.04 points mean gap |
| Put-call ratio (open interest) | 1.26 |
| Mean implied forward | 25,942.54 |
| ATM implied volatility | 13.14% |
| CRR vs BSM gap at 300 steps | ₹0.12 |

The solver found a volatility for 92 of 106 calls and 79 of 116 puts with a price above ₹0.50. The rest had prices that no volatility in its range reproduces.

## Key visualizations

### Volatility smile

![Volatility smile](images/volatility_smile.png)

### Implied forward check

![Implied forward check](images/implied_forward.png)

### Open interest profile

![Open interest profile](images/open_interest.png)

### CRR convergence

![CRR convergence](images/crr_convergence.png)

## Inputs

| Part | Spot | Rate | Time to expiry |
|---|---:|---:|---:|
| RELIANCE (simulated) | ₹1,284.70 | 6.50% | 15 days |
| NIFTY (snapshot) | 25,921.80 | 6.75% | 4 days (11 Dec 2026 snapshot) |

## Run it

Open in Colab, upload `nifty_option_chain.csv`, then run all cells.

Locally: `pip install yfinance scipy pandas numpy matplotlib`

## Known limitations

- The spot and option chain may not have been captured at exactly the same time.
- Results describe the 11 Dec 2026 snapshot, not current market values.
- Some prices, mostly away from the money, give no valid implied volatility and are excluded.
- No dividend yield, and BSM assumes constant volatility.
- The binomial tree prices European options only.

## Author

Abhishek Upadhyay, B.Com, FRM Part I candidate. [LinkedIn](https://www.linkedin.com/in/abhishek-upadhyay-221660277/)

*For learning purposes only. Not investment advice.*
