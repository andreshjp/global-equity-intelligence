# Global Equity Intelligence

> Analysis of global publicly traded companies using Price-to-Book (P/B) ratio and share price as valuation lenses. Identifies over- and undervalued companies by country, maps geographic concentration of listed firms, and surfaces cross-market patterns for investment intelligence.

---

## Overview

This project analyzes a dataset of ranked global publicly traded companies, combining financial valuation theory with geographic distribution analysis. The P/B ratio serves as the primary valuation metric: values below 1 signal that the market prices the company below its book value (potentially undervalued or in distress); values between 1–3 suggest fair value; values above 3 indicate market premium or overvaluation.

The analysis was conducted as an applied exercise in financial data analysis, applying economic reasoning to guide interpretation beyond raw statistics.

---

## Key Questions

1. What is the average P/B ratio across the global dataset?
2. Which countries have the highest and lowest average P/B ratios?
3. How are publicly traded companies distributed globally (by country)?
4. What is the range and distribution of P/B ratios for U.S. companies specifically?
5. Which countries have the highest average share prices?
6. What proportion of companies trade below book value (P/B < 1)?
7. How does the joint distribution of P/B ratio and share price look across the dataset?
8. Which countries carry the heaviest concentration of potentially distressed firms (P/B < 0)?

---

## Methodology

The analysis follows a structured sequence from univariate exploration to cross-variable and geographic comparisons:

- **Data validation:** Standardized country name inconsistencies (e.g., `USA` → `United States`) and verified field completeness.
- **Descriptive statistics:** Computed global averages and company counts; identified the top-ranked company (Rank 1) and extremes of the P/B and share price distributions.
- **Geographic segmentation:** Aggregated metrics by country origin; mapped ISO3 country codes using `country_converter` for treemap visualization.
- **Valuation classification:** Segmented companies into three buckets — undervalued (P/B < 1), fairly valued (1 ≤ P/B ≤ 3), and overvalued (P/B > 3) — and calculated each country's exposure to each category.
- **Joint distribution:** Built a P/B × share price contingency table using quantile-based binning to identify clustering patterns.
- **Correlation analysis:** Computed Pearson correlation between P/B ratio and share price; plotted the scatter with a regression overlay.

---

## Visualizations

| Chart | Description |
|-------|-------------|
| Top 10 countries by mean P/B ratio | Bar chart — countries where market assigns highest book value premium |
| Bottom 10 countries by mean P/B ratio | Bar chart — markets trading closest to or below book value |
| Company distribution treemap | ISO3-coded treemap showing global concentration of listed firms |
| Top 10 countries by mean share price | Bar chart — highest average stock prices by origin country |
| Bottom 10 countries by mean share price | Bar chart — lowest average stock prices |
| P/B × Share Price heatmap | Quantile-based contingency matrix — joint distribution and clustering |
| P/B vs. Share Price scatter | Correlation plot between valuation and price |

---

## Key Findings

- **USA dominates** the dataset in company count, followed by China and Japan — three markets account for the majority of listed firms globally.
- **Kuwait and Switzerland** show anomalously high average share prices relative to their company counts, reflecting local currency and market structure effects rather than valuation quality.
- **~X% of companies** trade at P/B < 1, concentrated in specific emerging markets and financial sector firms.
- P/B ratio and share price show **near-zero correlation**, confirming that share price alone is not a valuation signal — a common misconception in retail investing.
- **Negative P/B companies** (technically insolvent on a book-value basis) are distributed unevenly; certain markets show elevated concentration.

---

## Tech Stack

| Tool | Role |
|------|------|
| `Python 3` | Core analysis |
| `pandas` | Data manipulation and aggregation |
| `matplotlib` | Base plotting |
| `seaborn` | Statistical visualization |
| `squarify` | Treemap charts |
| `country_converter` | ISO3 code mapping |

---

## Project Structure

```
global-equity-intelligence/
├── analysis.py         # Full analysis script
└── companies.csv       # Dataset: ranked global public companies
```

---

## How to Run

```bash
pip install pandas matplotlib seaborn squarify country-converter

python analysis.py
```

Charts are saved as `.png` files in the working directory.

---

## Data

The dataset contains ranked global publicly traded companies with fields including company name, country of origin, stock symbol, share price (USD), and Price-to-Book ratio.

---

## Skills Demonstrated

`Python` · `pandas` · `Data Visualization` · `Financial Analysis` · `Equity Valuation` · `Geographic Data Analysis` · `seaborn` · `matplotlib` · `Investment Analysis`
