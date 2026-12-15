# 🛵 Rapido Ride-Demand Analysis & OLS Regression

![Python](https://shields.io)
![Databricks](https://shields.io)
![PySpark](https://shields.io)
![Statsmodels](https://shields.io)

An end-to-end **Exploratory Data Analysis (EDA)** and **Ordinary Least Squares (OLS) regression** project focused on understanding hourly Rapido ride demand across **Hyderabad**. This analysis investigates how ride volume responds to time patterns, local holidays, weather, traffic congestion, city events, driver supply, and historical demand trends.

---

## 🎯 Project Overview

The primary objective is to uncover hourly demand drivers and build an interpretable statistical model to estimate the number of ride requests (`requests`).

* 🔍 **Exploratory Data Analysis (EDA):** Deep dive into hourly ride metrics and supporting dimension tables.
* 🧹 **Data Quality & Profiling:** Missing-value audits, descriptive statistics, and temporal trend analysis.
* ⚙️ **Feature Engineering:** Selection across calendar, Telangana holidays, weather, traffic, supply, and lag variables.
* 📊 **Multicollinearity Checks:** Correlation heatmaps and Variance Inflation Factor (VIF) inspections.
* 📈 **OLS Modeling & Diagnostics:** Model training, test evaluation, residual diagnostics, and coefficient interpretation.
* ⚖️ **Feature Standardization:** `StandardScaler`-based OLS to compare predictor magnitudes on a unified scale.

---

## 🗄️ Dataset Summary

The analysis queries the Databricks table `workspace.rapido.fact_zone_hour` alongside supporting lookup tables.

| Attribute | Details |
| :--- | :--- |
| **Primary Table** | `workspace.rapido.fact_zone_hour` |
| **Dataset Dimensions** | 438,600 rows × 36 columns |
| **Time Coverage** | 1 January 2024 – 31 December 2025 |
| **Geographic Scope** | 25 Hyderabad zones |
| **Granularity** | Hourly, zone-level observations |
| **Target Variable** | `requests` |
| **Train / Test Split** | 80% / 20% (`random_state=42`) |

> **📌 Note on Data Access:** Supporting tables include zone metadata, hourly weather, and Telangana holiday calendars. Raw Databricks workspace tables are excluded from this repository; workspace access is required to re-execute the notebooks end-to-end.

---

## 🧩 Predictor Features (22 Variables)

| Category | Features Included |
| :--- | :--- |
| **⏰ Time & Calendar** | `month`, `dow`, `hour` |
| **🗓️ Holidays** | `is_holiday`, `pre_holiday_flag`, `post_holiday_flag` |
| **🌙 Religious & Seasonal** | `is_ramadan`, `is_eid` |
| **🌦️ Weather** | `temp_c`, `is_rain`, `rain_mm` |
| **🚦 Traffic & Events** | `traffic_index`, `event_intensity_city` |
| **🛵 Supply & Operations** | `available_drivers`, `avg_eta_min`, `surge_multiplier`, `avg_trip_km`, `avg_fare_inr` |
| **📉 Historical Demand** | `requests_lag_1`, `requests_lag_24`, `requests_roll_3` |
| **⚡ Peak Period** | `is_peak` |

---

## 🛠️ Tech Stack

* **Data Processing:** Python, Databricks, Apache Spark / PySpark, Pandas, NumPy
* **Statistical Modeling:** Statsmodels, Scikit-learn
* **Visualization:** Matplotlib, Seaborn

---

## 🔄 Analytical Workflow

1. **📥 Data Loading & EDA:** Loaded fact and dimension tables from Databricks; audited schemas, missing values, distributions, and hourly demand cycles.
2. **🧼 Data Preparation:** Filtered the target (`requests`) and 22 predictors; handled null/infinite values and cast features to numeric types.
3. **🔗 Multicollinearity Inspection:** Evaluated predictor relationships using correlation heatmaps and VIF scores prior to model fitting.
4. **📐 OLS Regression:** Split data (80/20 with `random_state=42`) and fitted an OLS regression model via `Statsmodels`.
5. **🩺 Evaluation & Diagnostics:** Assessed model fit (R², Adjusted R², MAE, MSE, RMSE) alongside visual checks (Actual vs. Predicted, Residuals vs. Fitted, Residual Histogram, and Coefficient Plots).
6. **⚖️ Standardized OLS:** Fitted `StandardScaler` strictly on training features, transformed test features, and refitted OLS to evaluate relative effect sizes.

---

## 📊 Model Performance

The final OLS iteration demonstrated strong, consistent fit across both training and holdout sets:

| Metric | Training Set | Test Set |
| :--- | :---: | :---: |
| **R²** | `0.9126` | **`0.9128`** |
| **Adjusted R²** | `0.9126` | **`0.9128`** |
| **MAE** | `2.856` | **`2.848`** |
| **RMSE** | `3.854` | **`3.840`** |

* **Key Performance Insight:** A test R² of **~0.913** indicates that the model accounts for **91.3%** of the variance in hourly ride requests under the random split.
* **Standardization Effect:** Scaling predictors aligns coefficient magnitudes for direct comparison without altering overall R² or error metrics.

---

## 🏆 Top Standardized Coefficient Insights

Ranked by absolute standardized OLS coefficient magnitude, the strongest predictors in the model were:

1. 🥇 **`requests_roll_3`** *(3-hour rolling demand average)*
2. 🥈 **`avg_eta_min`** *(Average driver estimated time of arrival)*
3. 🥉 **`available_drivers`** *(Active driver supply in zone)*
4. 🏅 **`requests_lag_24`** *(Same-hour demand from the previous day)*
5. 🏅 **`requests_lag_1`** *(Demand from the immediately preceding hour)*

> *Disclaimer: These values represent statistical associations within the model rather than causal proof.*

---

## ⚠️ Important Notes & Limitations

* **Random vs. Temporal Split:** Evaluation relies on a random 80/20 split. Production time-series forecasting should be validated using a strict chronological holdout.
* **Exclusion of MAPE:** Mean Absolute Percentage Error (MAPE) is omitted as a headline metric because zero-request hours cause percentage error instability.
* **Linearity Assumptions:** OLS captures linear relationships; residual diagnostic plots should be reviewed before operational decision-making.
* **Scope:** This repository is an analytical study rather than a live production forecasting pipeline.

---

## 📁 Repository Structure

```text
rapido-ride-demand-ols/
│
├── 📄 README.md
├── 📓 notebooks/
│   ├── 01_rapido_eda.html
│   ├── 02_ols_regression.html
│   ├── 03_ols_final_iteration.html
│   └── 04_standardized_ols.html
│
├── 📂 data/
│   └── README.md
│
└── 📈 results/
    └── OLS_REGRESSION.csv
```
*(Ensure exported HTML notebooks are renamed to match the layout above, and never commit proprietary or restricted datasets.)*

---

## 🚀 How to Reproduce

1. **Environment:** Open the notebooks inside a Databricks workspace with read access to `workspace.rapido` tables.
2. **Dependencies:** Verify that `pyspark`, `pandas`, `numpy`, `statsmodels`, `scikit-learn`, `matplotlib`, and `seaborn` are installed.
3. **Execution Order:**
   * Run `01_rapido_eda` to inspect data distributions and quality.
   * Run `02_ols_regression` followed by `03_ols_final_iteration` for baseline and final model diagnostics.
   * Run `04_standardized_ols` to inspect scaled predictor magnitudes.

---

## 💡 Key Takeaway

This project pairs thorough exploratory analysis with interpretable statistical modeling to decode hourly ride demand across Hyderabad. Achieving a test **$R^2$ of ~0.913**, the workflow highlights how recent demand momentum and real-time driver supply dynamics drive zone-level ride volume.

---

### 👨‍💻 Author

**Syed Mohiuddin Jeelani Jaffri**  
*Data Analytics | Exploratory Data Analysis | Statistical Modeling | OLS Regression*
