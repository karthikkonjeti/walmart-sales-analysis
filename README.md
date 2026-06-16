# Walmart Sales Performance Analysis & Forecasting

> SQL + Python analysis of 6,400+ weekly store records to surface seasonal patterns, store-level performance drivers, and revenue forecasts — with Tableau dashboards for stakeholder reporting.

**Stack:** Python · R · SQL · Tableau  
**Type:** Personal Project

---

## Problem

Retail performance varies dramatically by store, season, and department — but raw sales data doesn't tell you *why*. This project builds an end-to-end analysis pipeline to identify what's driving store-level results and forecast future performance for planning purposes.

---

## Approach

### 1 — Data Preparation (SQL + Python)
- Cleaned and joined multi-store weekly sales data across departments and time periods using SQL queries
- Handled missing values, outliers, and date parsing in Python (Pandas)
- Engineered features: rolling averages, year-over-year deltas, holiday flags, store-tier labels

### 2 — Exploratory Analysis (Python + R)
- Identified seasonal sales spikes — holiday weeks (Thanksgiving, Christmas, Super Bowl) drove disproportionate revenue
- Segmented stores by size and performance tier — top 20% of stores generated ~45% of total revenue
- Statistical analysis in R to validate trend patterns and test significance of seasonal effects

### 3 — Forecasting
- Built time series forecasting models to project weekly sales by store
- Evaluated multiple approaches for accuracy vs. simplicity tradeoff
- Forecasts designed to support inventory planning and staffing decisions

### 4 — Tableau Dashboard
- Store performance rankings with drill-down by department
- Seasonal trend visualization with forecast overlays
- KPI summary view for leadership: total revenue, YoY change, top/bottom performers

---

## Key Findings

- Holiday markdown weeks are the strongest revenue driver — stores that ran markdowns earlier outperformed peers by 8–12%
- Store size (sq ft) is a strong but not sole predictor of performance — high-performing smaller stores cluster around specific demographic profiles
- Seasonal forecasting accuracy improved significantly when holiday flags were included as features vs. pure time-series methods

---

## Project Structure

```
walmart-sales-analysis/
│
├── walmart_analysis.ipynb      # Python + SQL analysis notebook
├── walmart_analysis.R          # R statistical analysis
├── README.md
└── data/
    └── README.md               # Dataset source (Kaggle)
```

---

## Data Source

**Walmart Store Sales Forecasting** — Kaggle  
[kaggle.com/c/walmart-recruiting-store-sales-forecasting](https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting)

---

## How to Run

```bash
git clone https://github.com/karthikkonjeti/walmart-sales-analysis.git
cd walmart-sales-analysis

pip install pandas numpy matplotlib seaborn scikit-learn

jupyter notebook walmart_analysis.ipynb
```

For the R analysis:
```r
# In R or RStudio
source("walmart_analysis.R")
```
