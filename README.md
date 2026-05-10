# Unemployment Analysis in India — COVID-19 Impact Study

> **CodeAlpha Data Science Internship — Task 2**

An end-to-end exploratory data analysis of India's unemployment landscape from **May 2019 to October 2020**, with a focused lens on the economic shock triggered by the COVID-19 national lockdown (March 25, 2020).

---

## Table of Contents

- [Overview](#overview)
- [Datasets](#datasets)
- [Project Structure](#project-structure)
- [Analysis Sections](#analysis-sections)
- [Key Findings](#key-findings)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Screenshots](#screenshots)

---

## Overview

India's unemployment rate underwent one of its sharpest single-month surges in recorded history when a nationwide lockdown was imposed in response to the COVID-19 pandemic. This project uses CMIE (Centre for Monitoring Indian Economy) data to:

- Quantify the pre-COVID vs post-COVID unemployment shift
- Identify the most affected states
- Analyse the Rural vs Urban divergence
- Explore macro-regional and seasonal patterns

---

## Datasets

| File | Rows | Period | Key Features |
|------|------|--------|--------------|
| `Unemployment in India.csv` | 768 | May 2019 – Jun 2020 | State-level, Rural/Urban split |
| `Unemployment_Rate_upto_11_2020.csv` | 267 | Jan 2020 – Oct 2020 | Macro-region, latitude/longitude |

**Source:** [CMIE via Kaggle](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india)

Both datasets contain:
- Estimated Unemployment Rate (%)
- Estimated Employed
- Estimated Labour Participation Rate (%)

---

## Project Structure

```
CodeAlpha_UnemploymentAnalysis/
│
├── CodeAlpha_UnemploymentAnalysis.ipynb   # Main analysis notebook
├── Unemployment in India.csv              # Dataset 1
├── Unemployment_Rate_upto_11_2020.csv     # Dataset 2
├── README.md                             # This file
│
└── plots/
    ├── overall_trend.png
    ├── pre_post_covid.png
    ├── rural_urban_trend.png
    ├── top10_states.png
    ├── macro_regional.png
    ├── monthly_pattern.png
    └── correlation_heatmap.png
```

---

## Analysis Sections

| # | Section | Description |
|---|---------|-------------|
| 1 | **Title & Intro** | Problem statement and dataset overview |
| 2 | **Imports** | pandas, numpy, matplotlib, seaborn setup |
| 3 | **Load & Preview** | Shape, dtypes, head for both datasets |
| 4 | **Data Cleaning** | Strip column names, drop nulls, parse dates |
| 5 | **EDA** | Descriptive stats, value counts |
| 6 | **Overall Trend** | Monthly avg unemployment with lockdown marker |
| 7 | **Pre vs Post COVID** | Bar chart comparing the two periods |
| 8 | **Rural vs Urban** | Side-by-side time-series comparison |
| 9 | **State-wise Analysis** | Top 10 most affected states (horizontal bar) |
| 10 | **Macro-Regional** | North / South / East / West comparison |
| 11 | **Seasonal Pattern** | Month-wise average unemployment |
| 12 | **Correlation Heatmap** | Relationships between key numeric variables |
| 13 | **Conclusion** | Policy insights and recommendations |

---

## Key Findings

- **COVID-19 caused a >150% spike** in unemployment — from ~7–8% pre-lockdown to over 20% in April–May 2020.
- **Urban workers were hit harder** than rural workers during the lockdown, likely due to closure of formal-sector businesses.
- **Tripura, Haryana, and Jharkhand** showed chronically high unemployment even before the pandemic, signalling structural vulnerabilities.
- **Labour Participation Rate** declined alongside rising unemployment — evidence of the "discouraged worker effect."
- **Recovery was partial** by June 2020, suggesting that the economy had not fully absorbed the shock within the study period.

---

## Technologies Used

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| pandas | Data loading, cleaning, aggregation |
| NumPy | Numerical operations |
| Matplotlib | Base plotting engine |
| Seaborn | Statistical visualisations |
| Jupyter Notebook | Interactive analysis environment |

---

## Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Run the Notebook

```bash
git clone https://github.com/arsid69/CodeAlpha_UnemploymentAnalysis.git
cd CodeAlpha_UnemploymentAnalysis
jupyter notebook CodeAlpha_UnemploymentAnalysis.ipynb
```

---

## Screenshots

### Overall Unemployment Trend
![Overall Trend](overall_trend.png)

### Pre-COVID vs Post-COVID
![Pre Post COVID](pre_post_covid.png)

### Rural vs Urban
![Rural Urban](rural_urban_trend.png)

### Top 10 Affected States
![Top 10 States](top10_states.png)

### Monthly Seasonal Pattern
![Monthly Pattern](monthly_pattern.png)

### Correlation Heatmap
![Heatmap](correlation_heatmap.png)

---

## Author

**Arsalan Durrani**
CodeAlpha Data Science Internship — Task 2

---

*Data source: Centre for Monitoring Indian Economy (CMIE)*
