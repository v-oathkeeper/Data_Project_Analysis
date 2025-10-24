# Data Project Analysis

This repository contains two data analysis projects:

---

## 1️⃣ 911 Calls Data Capstone Project

**Notebook:** `01_911_Calls_Data_Capstone_Project.ipynb`  
**Dataset:** `911.csv`

### Description
- Analyze 911 call data to extract insights on call volume, reasons, and patterns.
- Tasks include:
  - Counting calls by zip code and town.
  - Analyzing the distribution of call reasons (EMS, Fire, Traffic, etc.).
  - Creating time-based features such as hour, month, and day of the week.
  - Visualizing data using **matplotlib** and **seaborn** (heatmaps, countplots, line plots).
  - Performing advanced visualizations such as groupby analysis and pivot tables.

### Libraries Used
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`

---

## 2️⃣ Finance Project (Bank Stocks Analysis)

**Notebook:** `03_Finance_Project.ipynb`  
**Dataset:** `all_banks` (contains stock prices for BAC, C, GS, JPM, MS, WFC)

### Description
- Analyze historical stock data of major banks to understand trends and risk.
- Tasks include:
  - Computing **daily returns** using `pct_change()`.
  - Plotting **pairplots** to visualize correlations between bank returns.
  - Finding **best and worst single-day returns** for each bank.
  - Calculating **standard deviation** to measure risk.
  - Visualizing **distributions** of returns for specific years (e.g., 2008, 2015).
  - Creating **moving averages**, **heatmaps**, and **candlestick plots**.
  - Performing technical analysis like **SMA** and **Bollinger Bands** using `plotly` or `pandas_ta`.

### Libraries Used
- `pandas`
- `numpy`
- `seaborn`
- `matplotlib`
- `plotly`
- `pandas_ta` (optional for technical analysis)

---

## How to Run

1. Clone the repository:
```bash
git clone https://github.com/v-oathkeeper/Data_Project_Analysis.git
```
2. Install required packages:
```bash
pip install -r requirements.txt
```
3.Open the notebooks in Jupyter or Colab and run the cells.

