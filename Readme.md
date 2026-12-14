# Option Pricing Model: Black-Scholes & GBM Monte Carlo

A Python quantitative finance notebook (`Option Pricing Model.ipynb`) that prices European Call and Put options on the Nifty 50 index (`^NSEI`) using both the analytical **Black-Scholes-Merton (BSM)** formula and a vectorized **Geometric Brownian Motion (GBM) Monte Carlo** simulation.

The model dynamically fetches 15 years of historical market data via `yfinance`, determines the valuation date, nearest option strike, and next monthly expiry automatically, and compares the closed-form BSM prices against 1,000,000 simulated price paths.

---

## Key Features

* **Automated Market Data Ingestion**: Downloads 15 years of daily closing prices for `^NSEI` using `yfinance` and computes daily log returns.
* **Dynamic Contract Parameterization**:
  * **Strike Selection (`get_nearest_strike`)**: Rounds the latest spot price to the nearest 50-point strike interval.
  * **Expiry Calculation (`get_next_monthly_expiry`)**: Finds the last Tuesday (`weekday=1`) of the current month, or advances to the next month if that date has already passed.
  * **Historical Volatility**: Estimates annualized volatility from 15 years of daily log returns ($\text{std} \times \sqrt{252}$).
* **Analytical Black-Scholes-Merton Pricing**: Computes $d_1$, $d_2$, Call ($C$), and Put ($P$) prices adjusted for continuous dividend yield ($q$).
* **Vectorized GBM Monte Carlo Simulation**: Simulates 1,000,000 paths across daily trading steps, calculates discounted expected payoffs, and reports standard errors.
* **Path Visualization**: Plots a 200-path sample alongside the median simulated path, initial spot price ($S_0$), and strike price ($K$).

---

## Mathematical Formulation

### 1. Model Parameters

| Symbol | Parameter | Calculation / Assumption in Notebook |
| :--- | :--- | :--- |
| $S$ | Spot Price | Latest `Close` price of `^NSEI` |
| $K$ | Strike Price | Spot rounded to nearest `50` |
| $r$ | Continuous Risk-Free Rate | $\ln(1 + 0.06) \approx 0.0583$ (6% annual assumption) |
| $q$ | Continuous Dividend Yield | $\ln(1 + 0.013) \approx 0.0129$ (1.3% annual assumption) |
| $\sigma$ | Annualized Volatility | $\text{std}(\text{daily log returns}, \text{ddof}=1) \times \sqrt{252}$ |
| $T$ | Time to Maturity (Years) | $(\text{Expiry Date} - \text{Valuation Date}).\text{days} / 365$ |

### 2. Black-Scholes-Merton (BSM) Model

For a European option with continuous dividend yield $q$:

$$
d_1 = \frac{\ln\left(\frac{S}{K}\right) + \left(r - q + \frac{1}{2}\sigma^2\right)T}{\sigma\sqrt{T}}
$$

$$
d_2 = d_1 - \sigma\sqrt{T}
$$

$$
C = S e^{-qT} N(d_1) - K e^{-rT} N(d_2)
$$

$$
P = K e^{-rT} N(-d_2) - S e^{-qT} N(-d_1)
$$

where $N(\cdot)$ is the standard normal cumulative distribution function (`scipy.stats.norm.cdf`).

### 3. GBM Monte Carlo Simulation

Simulated asset prices evolve over $N_{\text{steps}} = \max(\text{round}(T \times 252), 1)$ discrete steps of size $\Delta t = T / N_{\text{steps}}$:

$$
S_{t+\Delta t} = S_t \exp\left(\left(r - q - \frac{1}{2}\sigma^2\right)\Delta t + \sigma \sqrt{\Delta t}\, Z_{t+\Delta t}\right), \quad Z_{t+\Delta t} \sim \mathcal{N}(0, 1)
$$

Across $M = 1{,}000{,}000$ simulated terminal prices $S_T$, the discounted option prices and standard errors are:

$$
C_{\text{MC}} = e^{-rT} \cdot \frac{1}{M}\sum_{i=1}^{M} \max(S_T^{(i)} - K, 0), \qquad P_{\text{MC}} = e^{-rT} \cdot \frac{1}{M}\sum_{i=1}^{M} \max(K - S_T^{(i)}, 0)
$$

$$
\text{SE} = \frac{\text{std}(\text{Payoff})}{\sqrt{M}}
$$

---

## Prerequisites & Installation

The notebook was built with Python 3.13 and uses standard scientific computing and financial data libraries:

```bash
pip install pandas numpy yfinance matplotlib scipy
```

Required packages:

* `pandas`
* `numpy`
* `yfinance`
* `matplotlib`
* `scipy`

---

## Usage

1. Open `Option Pricing Model.ipynb` in Jupyter Notebook, JupyterLab, VS Code, or Google Colab.
2. Run all cells sequentially (`Run All`).
3. To adapt the model for another underlying asset, market convention, or simulation budget, adjust the configuration variables in the parameter setup and Monte Carlo cells:
   * `ticker`: Yahoo Finance symbol (default: `"^NSEI"`)
   * `lookback_years`: Historical window for volatility estimation (default: `15`)
   * `step`: Strike rounding interval in `get_nearest_strike` (default: `50`)
   * `weekday`: Target expiry weekday in `get_next_monthly_expiry`, where `0` = Monday, `1` = Tuesday, etc. (default: `1`)
   * `risk_free_rate` / `dividend_yield`: Assumed annual rates (default: `6.0%` and `1.3%`)
   * `sim`: Number of Monte Carlo paths (default: `1000000`)

---

## Sample Output

From the executed notebook run (`Valuation Date: 2026-12-11`, `Expiry: 2026-12-29`, $T = 0.0493$ years):

* **Spot ($S$)**: `25921.80`
* **Strike ($K$)**: `25900.00`
* **Annualized Volatility ($\sigma$)**: `0.1616`

| Metric | Black-Scholes | GBM Monte Carlo (1,000,000 Paths) | MC Standard Error |
| :--- | ---: | ---: | ---: |
| **Call Option Price** | 411.5483 | 411.8976 | 0.5840 |
| **Put Option Price** | 331.9358 | 331.5096 | 0.5050 |

The final cell also generates a high-resolution (`500 dpi`) plot of 200 sample GBM paths, the median path, the spot level $S_0$, and the strike level $K$.

---

## Assumptions & Limitations

* **Constant Rates & Volatility**: Risk-free rate (6%), dividend yield (1.3%), and historical volatility are treated as constant over the option's life; market-implied volatility (volatility smile/skew) is not modeled.
* **European Exercise**: Both models price European-style options exercised only at maturity.
* **Day-Count Convention**: Time to maturity $T$ uses calendar days divided by `365`, whereas volatility annualization and Monte Carlo step counts use `252` trading days per year.
* **Standard Error Basis**: The notebook computes standard error on undiscounted payoffs (`np.std(payoff) / np.sqrt(sim)`).
* **Stochastic Variance**: No fixed random seed is set for `np.random.standard_normal`, so Monte Carlo prices will vary slightly across runs.