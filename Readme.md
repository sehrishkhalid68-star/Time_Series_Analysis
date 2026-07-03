# Time Series Analysis & Anomaly Detection

##  Project Overview
This repository contains a comprehensive data analysis project focused on **Time Series Forecasting and Statistical Anomaly Detection**. The analysis tracks asset performance (specifically `Close` prices) over a multi-year period (2015–2021) to capture long-term growth trends, evaluate seasonal variance by month, and isolate periods of extreme market volatility.

By leveraging moving window techniques and statistical thresholds, this project successfully flags **69 key anomaly points** where market behavior diverged significantly from historical averages.

---

##  Key Insights & Visualizations
The analysis is broken down into four core phases, as visualized in the source documentation:

1. **Raw Time Series Exploration**: Plotting the long-term historical upward trend from 2015 through early 2021 to assess overall market direction.

![alt text](images/raw_time_series.png)

2. **Trend Smoothing (Rolling Averages)**: Implementation of rolling mean calculations to filter out daily high-frequency noise and reveal the true underlying momentum.

![alt text](images/rolling_avg_7days.png)

3. **Seasonal Aggregation**: Structuring data points across a 1–12 month cycle to pinpoint recurring annual highest and lowest performance windows.

![alt text](images/rolling_avg_30days.png)

4. **Anomaly Detection**: Identifying 69 distinct trading days where prices experienced unusual upward or downward spikes compared to normal baseline trading conditions.

![alt text](images/anomalies.png)

---

##  Tech Stack & Concepts Applied
* **Language:** Python
* **Libraries:** Pandas (Data manipulation & Rolling window operations), Matplotlib & Seaborn (Time series visualization)
* **Statistical Methods:** * Time Series Decomposition & Trend Analysis
  * Rolling Window Moving Averages
  * Outlier/Anomaly Detection (identifying values too far from the rolling average baseline)

---

##  Business Impact
Identifying these **69 anomalous days** provides critical intelligence for data-driven decision-making:
* **Risk Management:** Isolating extreme downward drops helps risk managers back-test strategies against severe market stress events.
* **Alpha Generation:** Pinpointing sudden upward spikes allows traders to analyze the exact catalysts (e.g., earnings reports, macroeconomic shifts) that trigger explosive momentum.
* **Operational Efficiency:** Distinguishing regular seasonal noise from genuine statistical anomalies ensures automated trading models don't trigger false alarms.

---

##  Repository Structure
```text
├── data/                  # Raw and processed historical datasets
├── notebooks/             # Jupyter notebook containing data cleaning, rolling calculations, and plots
├── README.md              # Project documentation
└── requirements.txt       # Necessary Python packages