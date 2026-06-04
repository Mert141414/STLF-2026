# Short-Term Power Load Forecasting (STLF)

This repository contains the official implementation for the Artificial Intelligence and Modeling course final project.

## Project Overview
This study implements 1-hour ahead load forecasting using the UCI Electricity Load Diagrams dataset. It covers:
* **Midterm Baselines:** Linear Regression, Random Forest, Vanilla LSTM, and GRU models.
* **Advanced Architecture:** Time Series Transformer (Positional Encoding + Multi-Head Attention).
* **Novel Contribution:** Hybrid LSTM + Bahdanau Attention Network enriched with exogenous features (temperature and cyclic time-of-day variables).

## Requirements
* Python 3.x
* TensorFlow / Keras
* Pandas, NumPy, Scikit-Learn

## Reproducibility
All neural network pipelines, sliding window sequence generators, and metric computation scripts are fully accessible within the repository to guarantee absolute reproducibility.
