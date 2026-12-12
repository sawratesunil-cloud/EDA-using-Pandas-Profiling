# 📊 Automated EDA on AmbitionBox Company Data (`ydata-profiling`)

An Exploratory Data Analysis (EDA) project using Python and **`ydata-profiling`** (formerly `pandas-profiling`) to inspect, validate, and summarize company data scraped from AmbitionBox.

---

## 🎯 Project Overview
After collecting company records via web scraping (`ambitionbox_companies.xls`), this project automates the initial data discovery phase by generating an interactive HTML profiling report covering variable types, summary statistics, missing values, and cardinality.

## 📂 Repository Structure
```text
├── data/
│   └── ambitionbox_companies.xls    # Scraped dataset (60 companies, 3 features)
├── notebooks/
│   └── ambitionbox_eda.ipynb        # Python script / Jupyter Notebook for profiling
├── reports/
│   └── ambitionbox_eda_report.html  # Generated interactive EDA report
├── requirements.txt                 # Project dependencies
└── README.md
