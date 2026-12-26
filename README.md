# Anchor Reversal Factor

**Abstract** This report constructs, enhances, and backtests an anchored reversal factor for the CSI 500 universe using Wind data from 2017-09-01 to 2025-12-31. The sample is formed from the union of historical CSI 500 constituents (1,182 stocks), avoiding survivorship bias. After cleaning 2,023 trading days of constituent data, the analysis produces a daily panel of 1,011,500 rows and 17 fields with consistent back-adjusted prices and flags for suspensions, ST status, limit moves, and missing values. The baseline anchored reversal factor uses a two-week direction window and a thirteen-week anchor window: if the current price is no lower than its level two weeks earlier, the recent low is the anchor; otherwise the recent high is the anchor. Two enhancements are then applied: volatility scaling, and cross-sectional OLS neutralization against log free-float market capitalization, CITIC Level-1 industry, the book-to-market ratio, and consensus FY1 net profit; the factor is also winsorized and standardized. A weekly backtest over 2018-2023 with 304 holding weeks forms ten equal-count portfolios, buys at the close of the next trading day, and excludes ST stocks while carrying untradable holdings forward. On a gross-return basis, the smallest-factor portfolio (G1) earns 4.82% annually and 8.07% annualized excess return over the CSI 500; the largest-factor portfolio (G10) earns -10.12%; and the G1-G10 long-short portfolio earns 15.83% with a Sharpe ratio of 1.013 and maximum drawdown of -13.78%. The mean weekly RankIC is 0.0237 (annualized ICIR 1.59, t-statistic 3.85, positive-IC share 56.91%). However, returns are non-monotonic across deciles (G3 leads in-sample), the long-only portfolio has a maximum drawdown of -38.12%, and high turnover makes returns highly cost-sensitive: at a 15 bps one-way fee, G1's annualized return falls to -3.20% and the long-short return to -0.86%. Overall, the anchored reversal factor displays some cross-sectional discrimination at the tails, but its economic value is constrained by drawdown, turnover, and transaction costs; out-of-sample data from 2024-2025 remain reserved for later validation.

**Keywords** anchored reversal factor; CSI 500; data cleaning; volatility enhancement; cross-sectional neutralization; weekly backtest; transaction costs

# Data Cleaning

## Introduction

The credibility of factor research begins with data quality. If the sample stock universe suffers from survivorship bias, if adjusted prices fail to reflect ex-rights and ex-dividend events, or if suspensions and missing values are handled improperly, subsequent factor rankings and backtest results may contain systematic bias. Data cleaning is therefore not merely a matter of formatting: it is the process of standardizing sample selection, time alignment, and field definitions.

This project follows the methodology of the BOCI Securities research report "Construction and Enhancement of the Anchored Reversal Factor" and uses data from the Wind financial terminal. This part covers only data cleaning (Steps 0 through 3). Winsorization, standardization, and neutralization belong to factor construction and are outside the scope of this section.

## Data Sources and Sample Design

### Data Sources and Time Period

The raw data were downloaded from Wind at daily frequency for 2017-09-01 through 2025-12-31. The period from 2017-09-01 to 2017-12-31 is used only for factor-window warm-up. The development and backtest period is 2018-01-02 to 2023-12-29, while the out-of-sample and paper-trading period is 2024-01-02 to 2025-12-31.

Table 1 Raw data files

| File | Rows | Stocks | Main content |
|---|---:|---:|---|
| `csi500_history_constituents_daily.csv` | 1,011,500 | 1,182 | Daily historical CSI 500 constituents |
| `csi500_constituents_daily_indicators.csv` | 1,011,500 | 1,182 | Constituent-day indicators (11 columns) |
| `prices_full.csv` | 2,391,186 | 1,182 | Full trading-day prices: 2,023 days × 1,182 stocks |
| `risk_warning_stocks_daily.csv` | 293,445 | 665 | Historical risk-warning list |

### Determination of the Sample Stock Universe

The CSI 500 contains 500 constituent stocks on each trading day. Over 2017-2025, however, the membership changes continually because of market-cap changes, index reviews, delistings, and mergers. Using only the latest constituent list to backtest history would omit stocks that were once CSI 500 members but were later removed or delisted, while including stocks that did not yet belong to the index at historical dates. This would introduce survivorship bias and look-ahead bias.

The study therefore first obtains the historical CSI 500 constituents by trading day, then takes the union of all stock codes that appeared during the study period as the universe for downloading market data and calculating factors. This historical union contains **1,182 stocks**, considerably more than the 500 constituents on any single trading day.

## Data Cleaning Methods

### Completeness, Uniqueness, and Temporal Consistency Checks

The cleaning process first checks each of the four raw files for date range, number of trading days, number of stocks, primary-key duplicates, and missing fields. The panel primary key is `(trade_date, wind_code)`. In addition, the trading calendar is constructed from the trading-date sequence in the constituent table and checked for strict monotonicity, weekend dates, and duplicate dates.

The trading calendar contains 2,023 trading days covering 2017-09-01 to 2025-12-31. The checks show a strictly increasing sequence, 0 weekend dates, and 0 duplicate dates.

### Suspension Identification and Classification of Missing Prices

Missing prices may arise because a stock has not yet listed, has already delisted, or is suspended during trading. Unless these causes are distinguished, a suspension may be mistaken for missing price data, or pre-listing nulls may be treated as outliers. This study classifies missing prices in the full price table into three types: observations before the first valid closing price are pre-listing missingness; observations after the last valid closing price are post-delisting missingness; and missing observations between the two are treated as suspected suspension missingness.

The check shows that all 164,777 missing values in the `close` field of `prices_full` occur before listing for 225 stocks; post-delisting missingness is 0 and interior missingness is 0. Wind's full price table carries forward the last pre-suspension closing price on suspension days. Suspension therefore cannot be judged from whether `close` is missing and must be identified from the `trade_status` field. The value distribution of this field is: Trading 1,002,550 rows, Suspended for one day 8,903 rows, Afternoon suspension 8 rows, Intraday suspension 2 rows, Morning suspension 1 row, and null 36 rows. Nulls are concentrated in `600270.SH` (27 rows) and `600068.SH` (9 rows).

Under the report's convention, only the full-day suspension value of `trade_status` is classified as a full-day suspension. Morning, afternoon, and intraday suspensions total 11 rows and are not counted as full-day suspensions.

### Price Adjustment and Continuity Checks

To remove price gaps caused by ex-rights and ex-dividend events, this study uses back-adjusted prices for factor and return calculations. Let $C_{i,t}$ be the unadjusted closing price of stock $i$ on trading day $t$, and let $A_{i,t}$ be its adjustment factor. The back-adjusted closing price is

$$
P^{adj}_{i,t} = C_{i,t} \times A_{i,t}.
$$

All adjustment factors are positive, ranging from 0.9801 to 6471.2775. To test the effectiveness of price adjustment, the study compares the number of extreme observations in unadjusted and adjusted returns, where the absolute return exceeds 0.21:

| Return definition | Number of rows with $\lvert r \rvert > 0.21$ | Number of rows with $\lvert r \rvert > 0.50$ |
|---|---:|---:|
| Unadjusted return | 584 | — |
| Adjusted return | 26 | 8 |

The results show that price adjustment reduces extreme return observations from 584 to 26, indicating that most ex-rights gaps have been removed. The remaining 26 rows mainly correspond to first-day listings, resumptions after suspension or delisting, and other trading days without price limits; these are genuine price moves rather than adjustment errors.

On this basis, the study adopts a unified convention: factor and return calculations use the back-adjusted price `close_adj`, while market capitalization and market-cap neutralization use the unadjusted price `close`. The two serve different purposes and must not be mixed.

### Field Definitions, Units, and Outlier Treatment

A magnitude and sign check of the numeric fields in the indicator table gives the following results: `close` ranges from 0.25 to 917.02 yuan; `adjfactor` from 0.9801 to 6471.2775; `free_float_shares` from 1,780 to 1,819,047.1763 ten-thousand shares; and `mkt_freeshares` from 341,940,000 to 204,353,910,000 yuan. All of these fields are greater than zero.

For the price-to-book ratio and its derived field: `pb_lf` has 722 negative rows involving four stocks, mainly because of negative net assets. The book-to-market ratio $BP_{i,t}$ is defined only when the price-to-book ratio $PB_{i,t}$ is positive:

$$
BP_{i,t} = \frac{1}{PB_{i,t}}, \quad PB_{i,t} > 0,
$$

and is left null otherwise. `west_netprofit_FY1` has 14,279 negative rows, corresponding to analysts' forecasts of losses; these are retained. Its 168,950 missing rows (missing rate 16.70%) arise from insufficient analyst coverage and are systematic missing values, which must not be filled with zero.

Let $MV_{i,t}$ denote free-float market capitalization and $N^{free}_{i,t}$ the number of free-float shares. The market-cap unit consistency check is based on the formula

$$
MV_{i,t} \approx N^{free}_{i,t} \times C_{i,t} \times 10000.
$$

Except for `689009.SH` (Ninebot-WD, a CDR), all samples satisfy this relationship. This stock has 866 mismatched rows, with a market-cap ratio of exactly 10, reflecting a different unit-conversion relationship between its free-float shares and CDR price. The treatment keeps the original `mkt_freeshares` value and does not recompute the stock's market value as `free_float_shares × close`.

### Classification and Treatment of Missing Values

Missing values are classified into two types by their mechanism. The first is event-driven missingness: any missing value in `mkt_freeshares`, `industry_citic`, `pb_lf`, `trade_status`, or `maxupordown`, totaling 65 rows, concentrated in `600270.SH` (27 rows), `601598.SH` (20 rows), `600068.SH` (9 rows), and `601868.SH` (9 rows). These relate mainly to individual events such as mergers by absorption and relisting. The second is systematic missingness: the 168,950 missing rows of `west_netprofit_FY1`, caused by the absence of analyst coverage. All missing values are kept as nulls during cleaning; no silent zero-filling or unconditional forward-filling is performed.

## Data Cleaning Results

### The Cleaned Data Panel

Cleaning produces `cleaned_panel.parquet`. The panel contains **1,011,500 rows** (2,023 trading days × 500 constituent stocks) and **17 fields**, with primary key `(wind_code, trade_date)`. Its fields are as follows:

| Field | Description |
|---|---|
| `wind_code`, `trade_date` | Primary key |
| `close`, `adjfactor`, `close_adj` | Unadjusted price, adjustment factor, back-adjusted price |
| `free_float_shares`, `mkt_freeshares`, `ln_free_float_mv` | Free-float shares, free-float market capitalization, log free-float market capitalization |
| `industry_citic` | CITIC Level-1 industry |
| `pb_lf`, `bp_lf` | Price-to-book ratio, book-to-market ratio |
| `west_netprofit_FY1` | Consensus forecast net profit (FY1) |
| `trade_status`, `is_suspended`, `maxupordown` | Trading status, full-day suspension flag, limit-up/limit-down flag |
| `is_st` | Risk-warning flag (matched from the historical list) |
| `in_csi500` | CSI 500 membership flag (all values in the cleaned panel are 1) |

Derived fields are calculated as follows:

$$
\begin{aligned}
P^{adj}_{i,t} &= C_{i,t} \times A_{i,t}, \\
BP_{i,t} &= \frac{1}{PB_{i,t}}\quad (PB_{i,t} > 0), \\
I^{susp}_{i,t} &= \mathbf{1}\{\text{full-day suspension}\}, \\
I^{ST}_{i,t} &= \mathbf{1}\{\text{listed on the risk-warning list on that date}\}, \\
I^{CSI500}_{i,t} &= 1.
\end{aligned}
$$

Here $MV_{i,t}$ is free-float market capitalization, and $\ln MV_{i,t}$ is its natural logarithm. In code these derived fields are `close_adj`, `bp_lf`, `ln_free_float_mv`, `is_suspended`, `is_st`, and `in_csi500`.

### Missing Values After Cleaning

After cleaning, the number of missing rows by field is: `mkt_freeshares` 34; `ln_free_float_mv` 34; `industry_citic` 65; `pb_lf` 36; `bp_lf` 758 (the union of 36 missing price-to-book observations and 722 negative price-to-book observations); `west_netprofit_FY1` 168,950; `trade_status` 36; and `maxupordown` 36.

# Factor Construction and Enhancement

## Design Rationale

### Anchoring Bias and the Disposition Effect

Traditional reversal factors measure price deviations using past returns and assume that stocks with larger prior declines are more likely to rebound. That definition embodies the idea of mean reversion but does not capture the irrational behavior of investors when choosing a reference point. The report notes that individual investors account for a high share of the China A-share market and that investors are commonly influenced by anchoring bias and the disposition effect: they often use historical prices or holding costs as references, tending to take profits early when prices rise while continuing to hold and waiting for a rebound when prices fall.

Reflecting these behavioral features, the anchored reversal factor no longer compares only the beginning and ending prices of a window. Instead, it selects different anchors depending on the recent direction of the stock. If the stock has recently risen, it uses the recent low as the anchor and measures how far the current price is above that low. If the stock has recently fallen, it uses the recent high as the anchor and measures how far the current price is below that high. This construction attempts to bring the factor closer to the reference prices investors actually use in decision-making.

### Parameter Settings

Let the current trading day be $T$. The past $i$ weeks are used to determine whether the stock has recently risen or fallen, and the past $j$ weeks define the anchor window. After parameter-stability testing, the report adopts the following baseline parameters:

- $i = 2$ weeks, about 10 trading days, to determine the short-term direction;
- $j = 13$ weeks, about 65 trading days, to determine the anchor window and compute volatility.

Because the project data are daily, the code translates these parameters into trading days: `I_DAYS = 10` and `J_DAYS = 65`. To align with the trading calendar, the anchor window includes the current trading day $T$ and the preceding 65 trading days, for a total of 66 trading days. The standard deviation of daily returns uses the 65 daily returns within this window.

## Baseline Anchored Reversal Factor

Let $P_{i,t}$ be the back-adjusted closing price of stock $i$ on trading day $t$. On trading day $T$, the current price is first compared with the price $i$ trading days earlier:

$$
P_{i,T} \ge P_{i,T-i}.
$$

If this condition holds, the stock has recently risen, and the lowest back-adjusted price in $[T-j,T]$ is used as the anchor. Otherwise, the stock has recently fallen, and the highest back-adjusted price in that window is used as the anchor:

$$
P^{anchor}_{i,T} =
\begin{cases}
\min_{s \in [T-j,T]} P_{i,s}, & P_{i,T} \ge P_{i,T-i}, \\[4pt]
\max_{s \in [T-j,T]} P_{i,s}, & P_{i,T} < P_{i,T-i}.
\end{cases}
$$

The baseline anchored reversal factor is defined as

$$
F^{\mathrm{raw}}_{i,T} = \frac{P_{i,T}}{P^{anchor}_{i,T}} - 1.
$$

A smaller factor value means the current price is closer to its recent low, which the report interprets as closer to a buying point and more bullish going forward. A larger factor value means the current price is closer to its recent high, interpreted as closer to a selling point and more bearish. Accordingly, subsequent groups are ranked from smallest to largest factor value, and the smallest group is the "expected-up portfolio".

In the code, `build_anchor_factor` uses `close_adj.shift(I_DAYS)` to obtain $P_{i,T-i}$, uses a rolling window of length `J_DAYS + 1` to compute the window minimum and maximum, and selects the anchor with the condition `p_t >= p_prev` before calculating the factor. If fewer than 66 trading days are available or the anchor is non-positive, the factor value is left null.

## Factor Enhancements

The report proposes two enhancements to improve the anchored reversal factor. It labels the removal of fundamental factors as "Enhancement 1" and the incorporation of volatility as "Enhancement 2". In the actual code order, volatility adjustment is applied first, followed by winsorization, standardization, and neutralization; both enhancements are ultimately reflected in `factor_final`.

### Enhancement 1: Removing Fundamental Factors

A reversal factor implicitly assumes that prices tend to mean-revert after a decline. However, a price decline may reflect either an overreaction in investor sentiment or a continued deterioration in fundamentals. If the decline is driven by deteriorating fundamentals, a reversal may not occur. To remove fundamental factors, the report uses analysts' consensus earnings forecasts and the stock's B/P valuation as proxies for fundamentals and neutralizes the factor against them.

Specifically, a cross-sectional ordinary least squares regression is run on each trading day:

$$
F^{\mathrm{vol}}_{i,t} = \alpha_t
+ \beta_t \ln MV_{i,t}
+ \sum_{k} \gamma_{k,t} Industry_{k,i,t}
+ \delta_t BP_{i,t}
+ \lambda_t NetProfitFY1_{i,t}
+ \varepsilon_{i,t}.
$$

Here, $MV_{i,t}$ is free-float market capitalization, `Industry` denotes CITIC Level-1 industry dummies, $BP_{i,t}$ is the book-to-market ratio, and $NetProfitFY1_{i,t}$ is consensus forecast net profit attributable to the parent company (FY1). The residual $\varepsilon_{i,t}$ is the factor value after removing the effects of industry, size, valuation, and earnings expectations.

In the code, this step is implemented by `add_neutralized`. On each trading day, only non-ST stocks with all control variables non-missing are used for fitting. Industry variables are generated as dummies using `pd.get_dummies(..., drop_first=True)`, an intercept is added, and `np.linalg.lstsq` is used to solve for coefficients and obtain residuals. Stocks with missing control variables or in ST status keep a null final factor value.

### Enhancement 2: Incorporating Volatility

The report notes that stocks with higher volatility tend to show stronger reversals after declines. Beyond industry and size, an individual stock's volatility is also influenced by market attention and the intensity of long-short trading. The report therefore incorporates the stock's own volatility into the anchored reversal factor.

Let the daily return of stock $i$ be

$$
r_{i,t} = \frac{P_{i,t}}{P_{i,t-1}} - 1,
$$

and let its daily return standard deviation over the window $[T-j,T]$ be

$$
\sigma_{i,T} = \operatorname{std}\left(r_{i,t}\right).
$$

The volatility-adjusted factor is then

$$
F^{\mathrm{vol}}_{i,T} = F^{\mathrm{raw}}_{i,T} \times \sigma_{i,T}.
$$

This adjustment amplifies the absolute magnitude of the factor for high-volatility stocks, making them more likely to enter the "expected-up portfolio" or the "expected-down portfolio".

In the code, this step is implemented by `build_vol_adj_factor`: it first applies `pct_change(fill_method=None)` to the back-adjusted close matrix, then computes the sample standard deviation of 65 daily returns using `rolling(65, min_periods=65).std(ddof=1)`, and finally multiplies it by the baseline anchored reversal factor to produce `factor_vol_adj`.

## Factor Preprocessing and the Final Factor

`Factor construction.py` combines factor enhancement and factor preprocessing in a single pipeline. The final factor is generated in the following order:

$$
F^{\mathrm{raw}}
\;\longrightarrow\;
F^{\mathrm{vol}}
\;\longrightarrow\;
F^{\mathrm{winsor}}
\;\longrightarrow\;
Z
\;\longrightarrow\;
F^{\mathrm{final}}.
$$

### Cross-sectional Winsorization

For each trading day, `factor_vol_adj` is winsorized at the 1st and 99th percentiles of the cross-section:

$$
F^{\mathrm{winsor}}_{i,t} = \min\left(\max\left(F^{\mathrm{vol}}_{i,t}, Q^{low}_t\right), Q^{high}_t\right).
$$

Here $Q^{low}_t$ and $Q^{high}_t$ are the daily cross-sectional 1st and 99th percentiles. Winsorization limits the influence of extreme values on standardization and the subsequent regression. The code implements it in `add_winsor` by grouping on `trade_date` and using `clip`; the step does not delete observations and only compresses extreme values.

### Cross-sectional Standardization

Within each trading day, the winsorized factor is standardized using a z-score:

$$
Z_{i,t} = \frac{F^{\mathrm{winsor}}_{i,t} - \mu_t}{\sigma^{\mathrm{cross}}_t},
$$

where $\mu_t$ and $\sigma^{\mathrm{cross}}_t$ are the daily cross-sectional mean and standard deviation (`ddof=0`). After standardization, each daily factor has a mean of 0 and standard deviation of 1, which facilitates subsequent regression and multi-factor combination. The code implements this step in `add_zscore`.

### Cross-sectional Neutralization

The final factor `factor_final` is the residual from a cross-sectional OLS regression of the standardized factor on the following variables:

- log free-float market capitalization `ln_free_float_mv`;
- CITIC Level-1 industry dummies `industry_citic`;
- book-to-market ratio `bp_lf`;
- consensus forecast net profit `west_netprofit_FY1`.

In the code, `add_neutralized` uses the same four groups of control variables as in Enhancement 1, but the dependent variable is the winsorized and standardized `factor_z`. The ranking of the residual remains consistent with the original factor direction: smaller factor values are more bullish.

# Backtest

This chapter follows the backtest design in the BOCI Securities research report "Construction and Enhancement of the Anchored Reversal Factor" and its implementation in `backtest.ipynb`. It explains the weekly group-backtest framework for the final factor `factor_final`, the trading constraints, and the definitions of the evaluation metrics. Within the current scope, this chapter retains only the backtest design and metric explanations; it does not include specific backtest results.

## Backtest Design

### Sample Period and Benchmark

The backtest uses four inputs: the cleaned constituent-day panel `cleaned_panel.parquet`, the factor panel `factor_panel.parquet`, the full trading-day price table `prices_full.csv`, and the CSI 500 index daily series `csi500_index_daily.csv`. The first three files are used to construct portfolio returns. The index series is used only as a benchmark to compute relative returns, and the benchmark uses exactly the same entry and exit dates as the stock portfolios.

The backtest sample runs from 2018-01-02 to 2023-12-29, the development period. Data from 2024-01-02 to 2025-12-31 are reserved for later out-of-sample testing and paper trading and are not included in this backtest. Because a weekly holding period requires an execution date corresponding to the next signal, terminal signals that cannot be evaluated independently are excluded from the sample. This leaves 304 evaluable holding weeks in `backtest.ipynb`, with signal dates from 2018-01-05 to 2023-12-15. The first holding period runs from 2018-01-08 to 2018-01-15.

### Weekly Rebalancing Timeline

Let the signal date of a week be $T$, its last trading day. The entry date is the next trading day after $T$, denoted $T+1$, and the exit date is the entry date corresponding to the next signal. Holding-period returns use back-adjusted closing prices:

$$
r_{i,t} = \frac{P_{i,\text{exit}(t)}}{P_{i,\text{entry}(t)}} - 1.
$$

In other words, the signal is generated at the weekly close, the portfolio is traded at the close of the next trading day, and it is rebalanced at the close of the next rebalancing date after one week. This timeline matches the report: the signal is generated at Friday's close, the portfolio is bought at Monday's close, and it is held for one week. If Friday or Monday is not a trading day, the nearest actual trading day is used. The benchmark return is

$$
r^{bench}_{t} = \frac{Index_{\text{exit}(t)}}{Index_{\text{entry}(t)}} - 1.
$$

### Grouping and Trading Rules

The backtest follows the sequence "signal → grouping → tradability filter at the execution date → equal-weight holding → next rebalancing".

#### Eligibility Universe

On each signal date $T$, stocks satisfying all of the following conditions form the candidate universe:

| Condition | Description |
|---|---|
| CSI 500 constituent | A CSI 500 constituent on the signal date |
| Factor available | `factor_final` is non-missing |
| Non-ST | `is_st == 0` |

Only stocks satisfying all three conditions participate in that day's ranking and grouping.

#### Long–Short Portfolio Test

- Stocks are sorted by `factor_final` in ascending order; ties are broken by ascending `wind_code` to ensure reproducibility;
- The candidate stocks are split into ten equal-count groups using `np.array_split`.

| Group | Factor-value position | Meaning |
|---|---|---|
| G1 | Smallest 10% | Expected-up portfolio (most bullish) |
| G2–G9 | Intermediate groups | Interior groups used to check ranking monotonicity |
| G10 | Largest 10% | Expected-down portfolio (most bearish) |

- Each group is equally weighted internally;
- `LS = G1 − G10` is the long–short portfolio return, used only as a factor diagnostic;
- Because of missing `factor_final` values and ST exclusions, the number of stocks entering the ranking each day is not a fixed 500, and the number of stocks per group is not a fixed 50. Across the full sample, a group contains about 40.5 stocks on average, with a minimum of 26 and a maximum of 49.

#### Tradability at the Execution Date

The signal date only produces the grouping; no trade is executed then. The portfolio is rebalanced at the close of the next trading day after the signal date (the execution date), and execution-date status is handled as follows:

| Stock status on the execution date | Tradable? | Portfolio treatment |
|---|---|---|
| Normal trading | Tradable | Included in the portfolio according to the current group |
| Full-day suspension (`is_suspended == 1`) | Not tradable | Keep the previous group and continue holding for one week |
| Limit-up or limit-down (`maxupordown != 0`) | Not tradable | Keep the previous group and continue holding for one week |
| Newly eligible but not tradable | Not tradable | Not included this period; wait for the next tradable opportunity |
| Already held, no longer eligible, and tradable that day | Tradable | Exit at this rebalance (for example, because of ST status, index removal, or missing factor value) |
| Already held, no longer eligible, and not tradable that day | Not tradable | Remain in the old group until a tradable rebalancing date |

#### Weights and Return Calculation

- Equal weighting within each group: each stock's weight is $1 /$ the number of stocks in the group;
- The portfolio's weekly return is the equal-weighted average of the holding-period returns of its stocks;
- Holding-period returns use back-adjusted closing prices: $r = P_{exit} / P_{entry} - 1$;
- `LS = G1 weekly return − G10 weekly return`;
- The benchmark return is the CSI 500 index return over the same entry and exit dates.

#### Transaction Cost Convention

- The report's group backtest is presented on a gross-return basis (excluding transaction costs);
- In addition to gross returns, `backtest.ipynb` performs a separate cost-sensitivity test: cost is computed as turnover × one-way fee, with fee levels of 0, 5, 10, and 15 bps;
- The cost test does not change the grouping and trading rules above; it is used only to evaluate the economic feasibility of the factor.

## Detailed Metric Definitions

The `performance_stats`, `compute_rank_ic`, `compute_ic_decay`, and cost-sensitivity functions in `backtest.ipynb` compute the following metrics. Unless stated otherwise, returns are the weekly return series $r_t$ ($t=1,\dots,N$), the annualization factor is 52 weeks per year, and the risk-free rate is 0.

### Annualized Return

Annualized return measures the average compound return of the strategy over the sample period and uses geometric annualization:

$$
R^{ann} = \left(\prod_{t=1}^{N}(1+r_t)\right)^{52/N} - 1.
$$

**Interpretation:** It converts the cumulative return over the sample into an "average annual growth rate", making it easier to compare samples of different lengths. If $R^{ann}$ is positive, the ending NAV is higher than the starting NAV.

**Caveats:** Annualized return depends on the sample period and the compounding assumption and cannot be extrapolated as future return. Weekly returns may be autocorrelated and volatility may cluster; annualizing by the power $52/N$ is only a common approximation. Gross returns and net returns after costs must be distinguished. This metric also ignores the path of volatility and drawdowns and should be read alongside risk metrics.

### Annualized Volatility

Annualized volatility measures the dispersion of weekly returns:

$$
\sigma^{ann} = s_r \sqrt{52},
$$

where $s_r$ is the sample standard deviation of weekly returns $r_t$ (`ddof=1`). It measures how far returns fluctuate around their mean, is the most common proxy for risk, and is the denominator of the Sharpe ratio.

**Caveats:** Standard deviation treats upside and downside moves equally and cannot distinguish "good volatility" from "bad volatility". It does not measure tail risk or maximum drawdown. Volatility clustering and autocorrelation in high-frequency data can bias simple annualization. Low volatility does not mean low loss risk.

### Sharpe Ratio

The Sharpe ratio measures the excess return earned per unit of volatility:

$$
Sharpe = \frac{R^{ann} - r_f}{\sigma^{ann}}.
$$

In `backtest.ipynb`, $r_f = 0$, so the Sharpe ratio is annualized return divided by annualized volatility.

**Interpretation:** A higher Sharpe ratio means more return per unit of volatility and can be used to compare the risk-adjusted performance of different portfolios over the same period.

**Caveats:** The Sharpe ratio assumes approximately normal returns and does not penalize extreme left-tail events; a strategy with large drawdowns can still have a decent Sharpe ratio. It is highly sensitive to the sample period, the volatility estimation window, and the risk-free rate assumption. Annualizing weekly data assumes weekly returns are independent and identically distributed, which does not hold exactly in practice. The Sharpe ratio also considers only return volatility, not transaction costs or liquidity.

### Maximum Drawdown

Maximum drawdown measures the largest decline of the NAV curve from a historical peak to a subsequent trough and is the most intuitive path-risk measure. Let cumulative NAV be $E_t=\prod_{s\le t}(1+r_s)$. Then

$$
MDD = \min_t \left( \frac{E_t}{\max_{s\le t} E_s} - 1 \right).
$$

The result is negative or zero; for example, -50% means a maximum drawdown of 50%.

**Interpretation:** Maximum drawdown answers "how much would an investor lose at worst if entering at the worst time?" It is closer to the actual holding experience than volatility and can be used to assess capital tolerance and position limits.

**Caveats:** Maximum drawdown captures only one extreme and does not show how long the drawdown lasted or how long recovery took. It is sensitive to the sample start and end; if the strategy later reaches a new high, ending the sample will understate the actual risk. Drawdown is based on the NAV path, and different rebalancing, transaction costs, and trading constraints change the result.

### Calmar Ratio

The Calmar ratio measures annualized return per unit of maximum drawdown:

$$
Calmar = \frac{R^{ann}}{\left|MDD\right|}.
$$

**Interpretation:** A higher Calmar ratio means more return per unit of drawdown risk, which suits investors who prioritize drawdown control. It complements the Sharpe ratio: Sharpe focuses on volatility, while Calmar focuses on tail drawdown.

**Caveats:** It becomes unstable or infinite when maximum drawdown is close to 0; it also depends on the sample period and drawdown path. When the sample is short or the strategy has not yet experienced a complete downturn, the Calmar ratio may be overstated.

### Excess Return over CSI 500

Excess return relative to the benchmark measures how much more or less the portfolio earns than the CSI 500 index. `backtest.ipynb` uses the difference in annualized returns:

$$
Excess = R^{ann}_{portfolio} - R^{ann}_{CSI500}.
$$

The benchmark uses the same entry dates, exit dates, and weekly return calculation as the portfolio.

**Interpretation:** Positive excess means the portfolio's annualized return exceeds that of the CSI 500; negative excess means it underperforms. For index-enhancement or style-rotation strategies, excess return is more important than absolute return.

**Caveats:** This definition is only a difference in annualized returns. It is not divided by tracking error or beta, so it is not equivalent to the information ratio; it ignores active risk and relative drawdown. If the benchmark's style differs greatly from the portfolio, industry and size exposures should be examined as well.

### Hit Rate

The hit rate measures the proportion of weeks with positive returns:

$$
WinRate = \frac{1}{N}\sum_{t=1}^{N} \mathbf{1}\{r_t>0\}.
$$

**Interpretation:** Hit rate is an experience-oriented metric that answers "in what proportion of weeks did the strategy make money?" A high hit rate does not imply high returns, because a single loss can be far larger than a single gain.

**Caveats:** The metric completely ignores return magnitude and tail losses; a low-hit-rate, high-payoff strategy can still be profitable. Weekly data are affected by suspensions, price limits, and missing values. Using 0 as the cutoff ignores very small positive or negative returns.

### RankIC

RankIC (rank-correlation information coefficient) measures the consistency between the factor ranking on each signal date and the next-period return ranking. `backtest.ipynb` defines the signal variable as

$$
signal_{i,t} = -\,F^{\mathrm{final}}_{i,t},
$$

because the report specifies that smaller factor values are more bullish; only after taking the negative sign does a positive RankIC mean the factor is effective. For each signal date $t$, it is computed among the candidate stocks of that day (non-ST, non-missing factor, and future return available):

$$
IC_t = \operatorname{Spearman}\left(signal_{i,t},\, r_{i,t\rightarrow t+1}\right).
$$

**Interpretation:** RankIC ranges from [-1, 1]. If its mean is significantly positive, stocks ranked higher by the signal also rank higher in future returns, indicating that the factor direction is effective; values closer to 1 imply stronger ranking ability. RankIC considers only ranks, is not affected by extreme return observations, and is more robust than Pearson correlation for factor stock selection.

**Caveats:** IC is a cross-sectional ranking relationship, not portfolio return. A factor with high IC but high turnover and high trading costs may still lose money. The number of stocks on each date, industry structure, and market conditions all affect IC. A small mean IC is not necessarily meaningless; it should be assessed together with volatility, the t-statistic, and stability.

### IC Standard Deviation

IC standard deviation is the standard deviation of the weekly RankIC time series:

$$
s_{IC} = \sqrt{\frac{1}{N-1}\sum_{t=1}^{N}\left(IC_t-\overline{IC}\right)^2}.
$$

**Interpretation:** It measures the stability of the factor's ranking ability. With the same mean, a larger IC standard deviation means IC is sometimes positive and sometimes negative and fluctuates sharply, making the factor less reliable.

**Caveats:** It treats positive and negative fluctuations symmetrically and does not distinguish favorable volatility from unfavorable drawdowns. The sample period, market conditions, and in-sample/out-of-sample split change the IC standard deviation. High IC volatility also signals that the factor's failure risk under different market environments should be examined.

### Annualized ICIR

ICIR (Information Coefficient Information Ratio) measures the ratio of factor information to information volatility. Its annualized form is

$$
ICIR^{ann} = \frac{\overline{IC}}{s_{IC}}\sqrt{52}.
$$

**Interpretation:** A higher ICIR means the factor's average ranking ability is stronger relative to its fluctuations, similar to a "Sharpe ratio at the factor level". It considers both mean IC and stability and is a core measure of factor quality. `backtest.ipynb` annualizes using 52 weekly periods.

**Caveats:** Annualization assumes weekly IC observations are independent, but actual IC may be serially correlated, which can overstate or understate the annualized value. ICIR does not directly reflect trading costs, turnover, or portfolio constraints. ICIR is unstable in short samples, and different universes, industry structures, and sample splits all affect ICIR.

### IC t-Statistic

The IC t-statistic tests whether the mean RankIC is significantly different from zero:

$$
t = \frac{\overline{IC}}{s_{IC}}\sqrt{N}.
$$

**Interpretation:** $N$ is the number of weeks for which IC can be computed. A larger $|t|$ gives stronger reason to reject the null hypothesis that the mean IC is zero, suggesting that the average ranking ability is not caused by random fluctuation. Typically, $|t|$ above 2 is approximately significant at the 5% level.

**Caveats:** The test assumes the IC series is independent, identically distributed, and approximately normal. Weekly IC often exhibits autocorrelation and volatility clustering, which understates the standard error and overstates the t-statistic. Newey-West or other robust standard errors are not applied. Statistical significance is not economic significance: the magnitude of IC, turnover, and costs must also be examined.

### Positive-IC Week Share

The positive-IC week share measures the proportion of weeks with positive RankIC:

$$
PositiveRatio = \frac{1}{N}\sum_{t=1}^{N}\mathbf{1}\{IC_t>0\}.
$$

**Interpretation:** It answers "in what proportion of weeks was the factor direction correct?" Similar to a hit rate, it measures signal ranking rather than portfolio return. A proportion above 50% means RankIC was positive in more than half of the weeks.

**Caveats:** The positive-IC week share ignores the magnitude and severity of IC values. Mean IC may be decent while the positive-IC share is not high, or vice versa. It cannot replace the mean, ICIR, or t-statistic, and different thresholds change the judgment.

### Monthly RankIC

The report presents factor information using monthly RankIC. Because `backtest.ipynb` computes weekly RankIC, it averages weekly IC observations within the same calendar month as an approximation to the monthly definition:

$$
IC^{month}_{m} = \frac{1}{K_m}\sum_{t\in month\ m} IC_t.
$$

Here $K_m$ is the number of computable weeks in that month. `monthly mean RankIC` is the mean of these monthly values.

**Interpretation:** Within-month averaging smooths weekly noise, is closer to the reporting convention, and is more suitable for observing factor effectiveness over a longer horizon.

**Caveats:** This is not a RankIC independently recomputed from monthly returns; it is the within-month average of weekly IC. Weekly IC within a month is autocorrelated, and the number of monthly observations is small. Months have different numbers of weeks, so a simple average may be affected by month length; statistical inference from this measure should be treated with caution.

### IC Decay

IC decay measures how the factor's predictive power changes across future holding horizons. `compute_ic_decay` computes the mean RankIC between the signal and cumulative holding returns over the next $h=1,\dots,8$ weeks:

$$
Decay_h = \overline{\operatorname{Spearman}\left(signal_{t},\, r_{t\rightarrow t+h}\right)}, \quad h=1,\dots,8.
$$

**Interpretation:** If Decay falls rapidly as h increases, the factor mainly predicts short-term returns and requires high turnover. If it declines slowly, the signal decays slowly and the rebalancing frequency may be reduced. It is an important basis for choosing the rebalancing period and assessing turnover costs.

**Caveats:** Multi-week forward returns overlap, making IC at different horizons highly correlated; they cannot be treated as independent tests. The cumulative nature of forward returns introduces serial correlation. IC at long horizons is unstable in small samples. IC decay describes only ranking relationships, not the decay of strategy returns.

### Turnover

Turnover measures what fraction of the portfolio is traded each week. `backtest.ipynb` defines it as the sum of the absolute changes in portfolio weights:

$$
Turnover_t = \sum_i \left| w_{t,i} - w_{t-1,i} \right|.
$$

Here $w_{t,i}$ is the equal weight of stock $i$ after the current rebalance, and $w_{t-1,i}$ is the weight after the previous rebalance. If the entire portfolio is replaced, both buy and sell changes are counted, so the value is approximately 2 rather than 1.

**Interpretation:** Higher turnover means more frequent trading and greater transaction costs, market impact, and execution difficulty. It is a key link between factor effectiveness and real-world implementability and is the input to the cost-sensitivity test.

**Caveats:** This turnover definition is two-sided traded notional (buys plus sells), not "one-way turnover" or "annualized turnover". Small weight differences from equal-weight rebalancing also generate trading. Actual transaction costs also depend on market impact, bid-ask spread, price limits, and liquidity. High turnover is not necessarily bad, but it must be evaluated alongside after-cost returns.

### Transaction Cost

Transaction costs are the actual costs paid when buying and selling stocks, including commissions, stamp duty, transfer fees, slippage, and market impact. `backtest.ipynb` uses a simplified estimate of turnover multiplied by a one-way fee rate:

$$
Cost_t = Turnover_t \times f,
$$

where $f$ is the one-way fee per unit of traded notional. The long–short portfolio pays costs on both legs, G1 and G10:

$$
r^{net}_{G1,t} = r_{G1,t} - Turnover_{G1,t}\times f,
\qquad
r^{net}_{LS,t} = r_{LS,t} - \left(Turnover_{G1,t}+Turnover_{G10,t}\right)\times f.
$$

**Interpretation:** The cost-sensitivity test observes changes in after-cost annualized return, excess return, and Sharpe ratio at different one-way fee levels such as 0, 5, 10, and 15 bps, to judge whether gross returns can cover trading costs and whether the strategy is economically feasible.

**Caveats:** 15 bps is an illustrative assumption; actual costs depend on brokerage commissions, fund size, liquidity of traded stocks, and the rebalancing method. The model applies a linear proportional cost and does not capture fixed minimum commissions or nonlinear market-impact costs. Weekly turnover includes small weight rebalancing. High-turnover factors are very sensitive to the fee rate, and gross returns cannot be treated as actually obtainable returns.

# Backtest Results and Analysis

This chapter presents and analyzes the backtest results generated by `backtest.ipynb` for the development sample from 2018-01-02 to 2023-12-29. Data from 2024-01-02 to 2025-12-31 are reserved for subsequent out-of-sample testing and paper trading and are not included here. The backtest contains 304 evaluable holding weeks. Because of missing `factor_final` values and ST exclusions, the number of stocks per group averages about 40.5, with a minimum of 26 and a maximum of 49.

## Summary of Group Performance

Table 4-1 reports the performance of the ten groups, the long-short portfolio, and the CSI 500 benchmark on a gross-return basis over the full sample. Annualization uses 52 weeks, and the risk-free rate is 0.

| Portfolio                   | Annualized return | Annualized volatility | Sharpe | Maximum drawdown | Calmar | Excess vs. CSI 500 | Hit rate |
| --------------------------- | ----------------: | --------------------: | -----: | ---------------: | -----: | -----------------: | -------: |
| G1 (smallest factor values) |             4.82% |                29.04% |  0.166 |          -38.12% |  0.126 |              8.07% |   50.66% |
| G2                          |             0.41% |                24.73% |  0.017 |          -38.44% |  0.011 |              3.66% |   49.67% |
| G3                          |             7.47% |                22.49% |  0.332 |          -27.79% |  0.269 |             10.71% |   50.33% |
| G4                          |             5.22% |                21.75% |  0.240 |          -29.78% |  0.175 |              8.47% |   50.66% |
| G5                          |             3.76% |                22.19% |  0.169 |          -32.43% |  0.116 |              7.01% |   51.64% |
| G6                          |             0.32% |                21.65% |  0.015 |          -30.21% |  0.011 |              3.57% |   50.66% |
| G7                          |             1.60% |                21.19% |  0.076 |          -29.40% |  0.055 |              4.85% |   51.64% |
| G8                          |             1.37% |                21.28% |  0.064 |          -33.27% |  0.041 |              4.62% |   51.32% |
| G9                          |            -5.97% |                21.99% | -0.271 |          -35.37% | -0.169 |             -2.73% |   49.34% |
| G10 (largest factor values) |           -10.12% |                27.04% | -0.374 |          -51.71% | -0.196 |             -6.87% |   48.36% |
| LS (G1 − G10)               |            15.83% |                15.62% |  1.013 |          -13.78% |  1.148 |                  — |   54.61% |
| CSI 500 benchmark           |            -3.25% |                22.53% | -0.144 |          -34.91% | -0.093 |              0.00% |   49.01% |

In terms of direction, the two tails are consistent with the report's expectations:

- G1 has an annualized return of 4.82% and annualized excess return of 8.07% over the CSI 500;
- G10 has an annualized return of -10.12% and excess return of -6.87%;
- The G1/G10 long-short portfolio has an annualized return of 15.83%, annualized volatility of 15.62%, Sharpe ratio of 1.013, and maximum drawdown of -13.78%;
- Ending cumulative NAV (starting at 1) over the full sample: G1 about 1.317, G3 about 1.523, G10 about 0.536, LS about 2.361, and CSI 500 about 0.825.

The ten groups are not strictly monotonic, however: G3 has an annualized return of 7.47% and Sharpe ratio of 0.332, both above G1, while intermediate groups G2, G6, and G8 have relatively low returns. This indicates that the factor's ranking has some ability to discriminate at the two tails, but the middle region is noisy; the ten groups should not be described as perfectly monotonic.

## Annual Returns

Compounding weekly returns by calendar year gives Table 4-2. The table selects G1, G3, G10, LS, and the CSI 500 benchmark; the full decile heatmap is shown in Figure 4-5.

| Year | G1 | G3 | G10 | LS | CSI 500 |
|---|---:|---:|---:|---:|---:|
| 2018 | -32.5% | -26.0% | -38.7% | 11.4% | -33.5% |
| 2019 | 50.7% | 31.4% | 18.3% | 26.0% | 26.7% |
| 2020 | 36.5% | 33.2% | 29.7% | 3.6% | 18.8% |
| 2021 | 22.9% | 23.7% | -9.4% | 32.4% | 11.4% |
| 2022 | -16.0% | 0.4% | -22.9% | 9.5% | -16.0% |
| 2023 | -8.2% | -5.4% | -18.4% | 12.0% | -12.0% |

By calendar year, factor performance varies considerably. In 2018 the market fell sharply and all ten groups had negative returns, yet LS still returned 11.4%. In 2019 the market rose broadly, and G1 gained 50.7%, well above G10's 18.3%. In 2020 G10 instead rose 29.7% while LS returned only 3.6%, indicating weak discrimination. In 2021 G1 was positive while G10 returned -9.4%, and LS reached 32.4%. In 2022 G3 posted a small positive return, G10 fell 22.9%, and LS returned 9.5%. In 2023 most groups declined, but LS still returned 12.0%. Overall, the long-short portfolio recorded positive returns in several years, but the magnitude was unstable, and the long-only G1 portfolio had negative returns in 2018, 2022, and 2023.

## RankIC and IC Decay

Table 4-3 reports statistics for the full-sample weekly RankIC. The signal variable is `-factor_final`, so a positive IC corresponds to the report's factor direction.

| Statistic | Value |
|---|---:|
| Weeks with computable IC | 304 |
| Mean RankIC | 0.0237 |
| RankIC standard deviation | 0.1072 |
| Annualized ICIR | 1.59 |
| IC t-statistic | 3.85 |
| Positive-IC week share | 56.91% |
| Monthly mean of weekly IC | 0.0252 |
| Average number of stocks ranked per week | 404.97 |

The mean RankIC is 0.0237 and the t-statistic is about 3.85, indicating that the average ranking relationship has some statistical significance. The positive-IC week share is 56.91%, slightly above half. The IC standard deviation is not low, indicating substantial week-to-week variation in ranking ability. An average of about 405 stocks are ranked each week, with a minimum of 353 and a maximum of 461, all below 500, mainly because of missing `factor_final` values and ST exclusions.

Table 4-4 reports IC decay. RankIC at forward horizon $h$ is computed from the signal and cumulative forward returns over the next $h$ weeks; the number of weeks declines slightly as $h$ increases.

| Forecast horizon (weeks) | Mean RankIC | Weeks |
|---:|---:|---:|
| 1 | 0.0238 | 303 |
| 2 | 0.0244 | 302 |
| 3 | 0.0234 | 301 |
| 4 | 0.0220 | 300 |
| 5 | 0.0199 | 299 |
| 6 | 0.0200 | 298 |
| 7 | 0.0186 | 297 |
| 8 | 0.0170 | 296 |

Mean RankIC declines slowly from 0.0238 at one week to 0.0170 at eight weeks: the decay is gradual but downward. Because multi-week forward returns overlap, Table 4-4 is descriptive evidence of signal decay rather than a set of independent tests.

## Cost Sensitivity

The turnover in `backtest.ipynb` is the sum of absolute weight changes, `Turnover = Σ|w_t − w_{t−1}|`; the one-way fee is charged per unit of traded notional, and the long-short portfolio pays on both the G1 and G10 legs. Over the full sample, G1 trades about 1.02 times its NAV per week on average, and G10 about 0.98 times, indicating relatively high turnover.

Table 4-5 presents annualized performance at different one-way fee levels:

| One-way fee | G1 annualized | G1 excess | LS annualized | LS Sharpe |
|---:|---:|---:|---:|---:|
| 0 bps | 4.82% | 8.07% | 15.83% | 1.013 |
| 5 bps | 2.08% | 5.32% | 9.98% | 0.639 |
| 10 bps | -0.60% | 2.65% | 4.42% | 0.283 |
| 15 bps | -3.20% | 0.04% | -0.86% | -0.055 |

As the fee rises, strategy returns fall rapidly. At a one-way cost of 15 bps, G1's annualized return is about -3.20%, its excess over the CSI 500 is only about 0.04%, LS's annualized return is about -0.86%, and its Sharpe ratio turns negative. High turnover therefore makes the strategy highly sensitive to trading costs, and gross returns under the report's convention cannot be interpreted directly as achievable net returns. The 15 bps level is illustrative; fixed commissions, nonlinear market impact, and differences across fund sizes are not modeled.

## Visual Analysis

### Figure 4-1 Cumulative NAV and Drawdown

![Figure 4-1 Cumulative NAV and drawdown (gross returns)](<data/backtest/figures/nav_drawdown.png>)

The top panel of Figure 4-1 shows the cumulative NAV for G1, G3, G10, LS, and the CSI 500 (starting at 1, gross returns), and the bottom panel shows drawdown. The LS curve trends upward and ends at about 2.36; G1 ends at about 1.32, above the CSI 500's about 0.825; and G10 declines steadily to about 0.54. G1 experiences a deep drawdown in 2018-2019 and falls markedly again in 2022, consistent with its maximum drawdown of -38.12%. LS has a smaller drawdown (-13.78%), but this should be interpreted cautiously because short-sale constraints in China's A-share market limit its investability.

### Figure 4-2 Annualized Returns and Sharpe Ratios by Decile

![Figure 4-2 Annualized returns and Sharpe ratios by decile (gross returns)](<data/backtest/figures/group_returns.png>)

The left panel of Figure 4-2 shows annualized returns by decile and the right panel shows Sharpe ratios. G3 is highest in-sample (annualized 7.47%, Sharpe 0.332), followed by G1 (4.82%, 0.166), while G10 is worst (-10.12%, -0.374). G9 and G10 have negative Sharpe ratios, and returns are clearly concentrated toward the large-factor-value tail. The figure illustrates the pattern of "discrimination at the two tails, non-monotonicity in the middle": the fact that G3 had the best historical performance does not justify treating G3 ex post as the predetermined portfolio. G3's advantage is an in-sample result that requires out-of-sample validation.

### Figure 4-3 RankIC Diagnostics

![Figure 4-3 RankIC diagnostics](<data/backtest/figures/ic_diagnostics.png>)

Figure 4-3 contains four panels: weekly RankIC and its 12-week rolling mean (top left), the distribution of weekly RankIC (top right), mean RankIC at horizons of one to eight weeks (bottom left), and within-month mean RankIC (bottom right). Weekly RankIC is noisy, and its 12-week rolling mean is positive most of the time but approaches or drops below zero in some periods. The distribution is centered slightly above zero, with a mean of about 0.0237. IC decays gradually with the forecast horizon. Monthly mean RankIC fluctuates between positive and negative values, with large negative values in some months. The figure suggests that the factor's average predictive ability is modest and unstable; neither a single IC observation nor a single NAV curve should be used alone.

### Figure 4-4 Turnover and Cost Sensitivity

![Figure 4-4 Turnover and cost sensitivity](<data/backtest/figures/turnover_cost.png>)

The left panel of Figure 4-4 shows weekly traded notional for G1 and G10 (`Σ|dw|`, including the 12-week mean); the two groups fluctuate around 1x over time. The right panel shows annualized return, excess return, and Sharpe ratio as the one-way fee rises from 0 to 15 bps. Both G1 and LS slope clearly downward; at 15 bps, G1's annualized return turns negative and LS's annualized return approaches -1%, indicating that costs are a central constraint on the strategy's economic viability.

### Figure 4-5 Heatmap of Annual Returns by Group

![Figure 4-5 Heatmap of annual gross returns by group (%)](<data/backtest/figures/annual_returns_heatmap.png>)

Figure 4-5 displays gross returns (%) for the ten groups, LS, and the benchmark from 2018 to 2023; colors range from red (negative) to green (positive). In 2018, returns were negative overall but LS was positive (11.4%); in 2019, returns were broadly positive and G1 was highest (50.7%); in 2020, both G10 and G1 were positive and LS was only 3.6%, indicating weaker style differentiation; in 2021, G10 turned negative and LS reached 32.4%; in 2022, most groups were negative, G3 was slightly positive, and LS was 9.5%; in 2023, all groups fell but LS still returned 12.0%. The heatmap shows marked year-to-year heterogeneity, and a single year's result is insufficient to judge long-term effectiveness.

## Discussion

If I had to summarize this factor in one sentence at a factor-review meeting, it would be: **a promising research signal at the two tails, but not yet a production-ready alpha.**

The numbers are not bad. G1 beats the CSI 500 by 8.07 percentage points annualized, G10 loses 10.12%, and the long-short portfolio earns 15.83% with a Sharpe ratio of 1.013 and maximum drawdown of -13.78%. The mean RankIC is 0.0237 with a t-statistic of 3.85, annualized ICIR of 1.59, and a positive-IC week share of 56.91%. That is enough to keep the factor on the research agenda: the direction is consistent with the report, the long-short spread is not trivial, and the IC is not trivially zero.

But I would not sign it off for production yet. My pushback would be organized around the following points.

### Long-only is the real test, and it is mediocre

The product that can actually be sold is G1, not LS. G1 earns 4.82% annualized with 29.04% volatility, a -38.12% maximum drawdown, and a Sharpe ratio of 0.166. Much of its 8.07 percentage-point excess return comes from the CSI 500 falling 3.25% a year over this sample, not from an attractive absolute return. A long-only allocator would ask a fair question: why pay high turnover for a mid-single-digit return with 29% volatility and a drawdown close to 40%?

### The long-short spread is a research number, not an investable P&L

LS looks much better than G1: 15.83% annualized return, Sharpe 1.013, and only -13.78% maximum drawdown. But those are gross returns. In the A-share market, short selling is constrained and costly; borrow availability, financing costs, and the difficulty of shorting the G10 basket can materially reduce the realizable spread. Both legs contribute to the spread: G1 outperforms the benchmark by 8.07 percentage points while G10 underperforms by 6.87 percentage points. Treating the long-short Sharpe as a portfolio Sharpe available to investors would be misleading.

### It is a tail factor, not a clean monotonic score

G3 earns 7.47% annualized with a Sharpe of 0.332, both higher than G1, while G2, G6, and G8 are weak. The ten groups do not line up monotonically with factor value. In practice I would treat this as a signal with discrimination at the two tails and substantial noise in the middle, not as a linear score for a decile ladder. Nor would I pick G3 after seeing the backtest and call it the strategy: its advantage is an in-sample fact and may be sample noise. Whether G3 still leads out of sample is a separate research question, and it is not a reason to change the ex-ante definition of G1.

### The edge is too thin relative to turnover

Turnover is around 1x portfolio NAV per week, which is high for a weekly signal. At a 5 bps one-way fee, G1's annualized return falls from 4.82% to 2.08% and LS from 15.83% to 9.98%; at 10 bps G1 is already at -0.60%; at 15 bps G1 is at -3.20% and LS at -0.86%. In other words, the gross result is not robust to realistic trading costs. The slow IC decay (mean RankIC still about 0.017 at an eight-week horizon) suggests there may be room to reduce rebalancing frequency, smooth the signal, or use buffer rules, but that is a new implementation to test, not a conclusion to assume.

### Stability and attribution are not yet proven

G1 had negative annualized returns in 2018, 2022, and 2023, and in 2020 LS earned only 3.6% while G10 rose 29.7%. Monthly mean RankIC switches sign in some periods. The IC t-statistic assumes independent, identically distributed observations; weekly IC has autocorrelation and volatility clustering, so standard errors should be checked with Newey-West or similar methods. The sample covers only 304 weeks (2018-2023), and the factor parameters (i = 2 weeks, j = 13 weeks) come from the report rather than from an independent search on this sample. That is reassuring in one sense, but it does not eliminate the broader multiple-testing concern, and the 2024-2025 data have not been used for out-of-sample validation.

I would also want a full attribution before trusting the residual factor. Neutralization against industry dummies, log free-float market capitalization, B/P, and consensus FY1 net profit is a linear control, not a guarantee of zero exposure. The residual may still carry nonlinear size, beta, liquidity, volatility, or crowding exposure. The factor is built from a volatility-scaled reversal measure, so a correlation check against existing reversal, volatility, and liquidity factors is essential. With an average group size of 40.5 stocks (range 26-49), equal weighting, and no explicit liquidity screen, I would also ask whether the alpha is concentrated in hard-to-trade names and what the capacity is.

### What I can do next

1. Freeze the factor definition and run the reserved 2024-2025 sample as a true out-of-sample test before any tuning. Report all same metrics, including group returns and costs.
2. Replace the illustrative cost model with a realistic one covering commissions, stamp duty, slippage, market impact, borrow fees, and financing costs; estimate capacity as a function of AUM.
3. Test lower-turnover implementations: signal smoothing, overlapping portfolios, longer holding horizons (the IC decay suggests eight weeks may be feasible), or buffer zones. Compare net Sharpe, net return, and drawdown, not gross IC alone.
4. Run factor attribution: regress against size, value, profitability, investment, momentum/reversal, beta, liquidity, and volatility, and test incremental alpha over the existing factor library.
5. Check whether the G3 anomaly survives out of sample and whether the G1/G10 tails behave differently in different market regimes. Do not redefine the strategy around G3 based on this sample.
6. For a long-only product, test top-N equal-weighted portfolios with liquidity filters and estimate the incremental value of this factor in combination with other low-correlation signals.

### Bottom line

| Dimension | Evidence | Practitioner verdict |
|---|---|---|
| Predictive power | Mean RankIC 0.0237; ICIR 1.59; t-statistic 3.85; positive weeks 56.91% | Modestly positive, worth tracking |
| Cross-sectional monotonicity | G3 beats G1; G2/G6/G8 weak | Tail-only signal, no monotonic ladder |
| Long-only economics | G1: 4.82% return, 29.04% volatility, -38.12% max drawdown, Sharpe 0.166 | Not attractive standalone |
| Long-short economics | LS: 15.83% return, Sharpe 1.013, -13.78% max drawdown; gross | Attractive on paper; short constraints limit implementation |
| Cost resilience | At 15 bps: G1 -3.20%, LS -0.86% | Fragile; needs turnover reduction |
| Temporal stability | G1 negative in 2018, 2022, 2023; 2020 LS only 3.6% | Mixed; regime-dependent |
| Out-of-sample evidence | 2024-2025 reserved | Not yet proven |
| Production readiness | No OOS, no realistic cost, no capacity analysis | Research watchlist only |

My verdict: keep the anchored reversal factor in the research library and give it a clean out-of-sample test, but do not allocate to it as a standalone strategy. It is a candidate tail signal whose real value will be determined by after-cost performance, capacity, and incremental information after controlling for existing factors. It is research-worthy, not yet investable.
