# EmailCountForecastingProject
Time Series Forecasting of Contact Center Email Volume (30-day Horizon) for Staffing Optimization, featuring critical data validation and XGBoost modeling.
# Contact Center Email Volume Forecasting📧

# Project Overview

This project implements a machine learning-based Time Series Forecasting solution to predict the daily email volume of a large contact center over a 30-day horizon. The primary business goal was staffing optimization, allowing management to strategically hire the appropriate number of short-term contract staff to meet anticipated demand.
The project was developed during my internship with a bank, utilizing real-world operational data.

# Key Contributions & Technical Highlights

This project stands out not just for the modeling results but for the crucial data quality intervention performed during the Exploratory Data Analysis (EDA) phase.

**1. Critical Data Validation (The Missing Month)**

During the initial EDA, I identified a significant anomaly : an entire month of historical data was missing from the time series. If this omission had gone unnoticed, the resulting forecasting models would have been severely biased and unreliable, potentially leading to costly over- or under-staffing decisions. The immediate identification of this missing time chunk was crucial for the team, enabling them to retrieve the complete, unbiased dataset.

**2. Feature Engineering & Selection**

The core of the forecasting solution relied on generating powerful, relevant features:

Lagged Features (lag_30)

Calendar Features: Engineered binary features for is_weekend and is_holiday to capture operational variations.

**3.Forecasting Strategy: Direct Multi-Step**

The forecasting pipeline utilized a Direct (or Global) Multi-Step Strategy for the 30-day horizon. The model was trained using the actual email count from 30 days prior (lag_30) and the engineered calendar features, allowing it to predict the target period directly.

**4. Model Performance**

A competition was conducted between several robust machine learning models (Random Forest, XGBoost, LightGBM) against a statistical baseline (Prophet).
XGBoost produced the best performance with the lowest MAE (650 emails/day) and competitive MAPE (19.5%). Random Forest followed closely. Prophet performed the worst and failed to capture operational daily patterns in email volume.

**5. Methodology**

Data Cleaning: Robust two-stage date parsing was implemented to correctly handle mixed date formats (DD/MM/YYYY vs MM/DD/YYYY) and minimize data loss.

Time Series Preparation: Data was sorted, resampled to ensure daily continuity, and the date column was set as the index.

Feature Creation: Creation of lag and calendar features.

Modeling: Training and evaluation using tree-based regressors (XGBoost, Random Forest).

