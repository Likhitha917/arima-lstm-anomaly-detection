# arima-lstm-anomaly-detection

## Overview
A hybrid anomaly detection model for IoT network time-series data. ARIMA captures linear trends and seasonality, while an LSTM network learns complex non-linear patterns; together they model normal network behavior and flag deviations as anomalies.

## Features
- Hybrid ARIMA + LSTM architecture for time-series modeling
- Detects point and contextual anomalies in IoT network traffic
- Residual-based anomaly scoring with configurable thresholds
- Preprocessing for missing values, scaling, and sequence windowing
- Evaluation with precision, recall, F1-score, and ROC-AUC

## Tech Stack
- Python
- statsmodels (ARIMA)
- TensorFlow / Keras (LSTM)
- pandas and NumPy
- scikit-learn
- Matplotlib

## How It Works
1. IoT network time-series data is cleaned, scaled, and split into sequences.
2. ARIMA models the linear component of the series and produces residuals.
3. An LSTM network learns the non-linear patterns in the data and residuals.
4. Prediction errors are scored against a threshold; large errors are flagged as anomalies.

## Getting Started
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Place your time-series data in `data/`.
4. Train the model: `python train.py`
5. Detect anomalies: `python detect.py`
