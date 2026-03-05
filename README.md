# Avocado Price & Demand Forecasting

Time series analysis and forecasting of avocado prices and sales volumes across 54 U.S. markets using ARIMA, Exponential Smoothing, and Bayesian methods — applied to weekly retail scanner data from the Hass Avocado Board (Jan 2015 – Mar 2018).

[View Report](report.pdf) | [View Slides](presentation.pdf)

## Team
- Arturo Juarez Jr.
- Alex Edwards
- Mauro Cardona Reyes
- Raghu Subramanian

## Methods
- **ARIMA** — best-performing model for both price and volume forecasting
- **Simple Exponential Smoothing (SES)** — baseline comparison
- **Bayesian AR(1)** — probabilistic forecasting framework
- **Naive Forecasting** — benchmark

## Key Results
| Series | Best Model | MAPE |
|---|---|---|
| Average Price | ARIMA(1,1,0) | 7.3% |
| Total Volume | ARIMA(0,1,1) | 9.2% |
| PLU 4046 (Small/Medium) | ARIMA | 7.1% |
| PLU 4225 (Large) | ARIMA | 8.7% |
| PLU 4770 (Extra-Large) | ARIMA | 13.9% |

- ARIMA reduced forecast error by ~21% over the naive baseline
- Estimated $20K/week savings for a $1M revenue retailer; $50–100M annually for national chains
- Higher-volume SKUs forecast more accurately; niche products require larger safety stock buffers

## Repository Structure
```
├── Avocado_Analytics_Complete.Rmd      # Full analysis (EDA + modeling)
├── Avocado_Consolidated_Report.Rmd     # Consolidated report
├── ForecastingProject.Rmd              # Forecasting models
├── report.pdf                          # Final written report
└── presentation.pdf                    # Slide deck
```

> **Note:** Dataset (`avocado.csv`) not included. Source: [Hass Avocado Board](https://hassavocadoboard.com/) via Kaggle.

## Technologies
- R, forecast, ggplot2, tseries, Bayesian AR modeling

## Course
Analytics for Supply Chain and Distribution Planning (OM 286) — UT Austin McCombs School of Business, Fall 2025
