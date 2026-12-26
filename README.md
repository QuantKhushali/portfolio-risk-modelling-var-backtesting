# Portfolio Risk Modelling, VaR Analysis and Backtesting

## Project Overview

This project focuses on quantitative portfolio risk modelling using three Value at Risk (VaR) methodologies: Variance-Covariance, Historical Simulation and Monte Carlo Simulation.

The objective is to estimate potential portfolio losses at 95% and 99% confidence levels, compare the results across methodologies, and evaluate the Variance-Covariance model using the Basel Traffic Light Approach.

## Portfolio Construction

| Company | Ticker | Portfolio Weight | Investment |
|---|---|---:|---:|
| Bank of America | BAC | 30% | $300,000 |
| JPMorgan Chase | JPM | 30% | $300,000 |
| Morgan Stanley | MS | 40% | $400,000 |
| **Total** | | **100%** | **$1,000,000** |

- Initial Portfolio Value: $1,000,000
- VaR Time Horizon: 1 Trading Day
- Confidence Levels: 95% and 99%
- Data Source: Yahoo Finance

## VaR Methodologies

### 1. Variance-Covariance VaR

Estimates portfolio risk using historical mean returns, portfolio standard deviation and the covariance matrix, assuming normally distributed returns.

### 2. Historical Simulation VaR

Uses the empirical distribution of historical portfolio returns to estimate potential losses without imposing a normal-distribution assumption.

### 3. Monte Carlo Simulation VaR

Generates 10,000 simulated daily stock-return scenarios using a multivariate normal distribution based on historical mean returns and covariance.

## Comparative VaR Results

| Confidence Level | Variance-Covariance | Historical Simulation | Monte Carlo |
|---|---:|---:|---:|
| 95% | $24,617.36 | $24,161.05 | $24,794.87 |
| 99% | $35,203.13 | $37,786.00 | $34,804.98 |

### Key Observations

- All three methods produce relatively similar estimates at the 95% confidence level.
- Historical Simulation produces the highest VaR at the 99% confidence level.
- Variance-Covariance and Monte Carlo estimates are relatively close because both use a normal-distribution assumption.

## Backtesting – Basel Traffic Light Approach

The Variance-Covariance model was evaluated using a separate out-of-sample testing period.

- Estimation period: December 2020 – December 2025
- Testing period: December 2025 – December 2026
- Testing observations: 251 trading days
- Confidence levels: 95% and 99%

### Backtesting Results

| Metric | 95% VaR | 99% VaR |
|---|---:|---:|
| VaR Threshold | $24,693.52 | $35,320.42 |
| Actual Exceptions | 12 | 4 |
| Actual Exception Rate | 4.78% | 1.59% |
| Expected Exception Rate | 5% | 1% |

The 99% VaR model recorded four exceptions and was classified in the Green Zone under the Basel Traffic Light Approach.

## Technologies Used

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- yfinance
- Google Colab

## Key Learning Outcomes

- Portfolio risk measurement using Value at Risk.
- Implementation of three VaR methodologies.
- Covariance analysis and portfolio volatility estimation.
- Monte Carlo simulation for financial risk modelling.
- VaR exception analysis and Basel Traffic Light backtesting.

## Model Limitations

- Variance-Covariance and Monte Carlo methods assume multivariate normally distributed returns.
- Historical Simulation depends on the selected historical sample.
- Backtesting uses a fixed VaR threshold estimated from the five-year estimation period.
- Traffic Light classification evaluates exception frequency, not exception independence.

## Repository Structure

- `01_VaR_Calculation.ipynb` – Implementation and comparison of three VaR methodologies.
- `02_VaR_Backtesting.ipynb` – Out-of-sample Variance-Covariance VaR backtesting.

## Disclaimer

This project is developed for educational and quantitative finance learning purposes only. It does not constitute investment advice.
