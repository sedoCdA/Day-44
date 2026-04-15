# Time Series Assignment - Week 08 (Monday)

## Overview

This project solves two real-world problems:

1. Sales Forecasting (E-commerce)
2. Equipment Failure Prediction (Sensor Data)

The workflow includes:
- Data understanding
- Data cleaning
- Time series modeling
- Evaluation
- Business interpretation
  
## THEORY
### 1. Time Series

Time series data is data collected over time. It has:
- Trend
- Seasonality
- Noise

---

### 2. Stationarity

A stationary series has:
- Constant mean
- Constant variance

Why important:
Most models like ARIMA require stationarity.

Test used:
ADF (Augmented Dickey Fuller Test)

---

### 3. ARIMA Model

ARIMA stands for:
- AR (Auto Regression)
- I (Integration / Differencing)
- MA (Moving Average)

Used for non-seasonal forecasting.

---

### 4. SARIMA Model

SARIMA extends ARIMA by adding:
- Seasonal components

Useful when:
- Weekly patterns
- Monthly trends exist

---

### 5. Train-Test Split in Time Series

Important rule:
Do NOT randomly split

Correct way:
Split based on time order

---

### 6. Evaluation Metrics

For forecasting:
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)

Business meaning:
Lower error = better inventory planning

---

### 7. Sensor Failure Prediction

Goal:
Predict equipment failure in next 24 hours

Challenges:
- Imbalanced data
- High cost of missed failure

---

### 8. Model Choice Justification

Sales:
- ARIMA for baseline
- SARIMA for seasonality

Sensor:
- Logistic Regression (simple baseline)

---

## Key Decisions

- Used forward fill for missing sensor data
- Used time-based split (not random)
- Compared ARIMA vs SARIMA
- Focused on MAE for business interpretation

---

## Business Insights

Sales:
- Seasonal trends exist (weekly pattern)
- SARIMA performs better than ARIMA

Sensor:
- Predictive features help detect failure early
- Model helps reduce downtime risk

---

## Future Improvements

- Use Prophet for better forecasting
- Use LSTM for sensor prediction
- Hyperparameter tuning

