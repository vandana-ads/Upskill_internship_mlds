# Predictive Maintenance: Turbofan Engine RUL Prediction

## Project Overview

This project focuses on Predictive Maintenance for turbofan engines. The objective is to predict the Remaining Useful Life (RUL) of a turbofan engine, which represents the number of operational cycles remaining before failure.

The project uses the NASA C-MAPSS turbofan engine dataset containing multivariate time-series data from different engine trajectories.

## Problem Statement

Predict the number of remaining operational cycles before failure for a turbofan engine using historical operational settings and sensor measurements.

## Objectives

- Analyze turbofan engine sensor data.
- Preprocess and clean the dataset.
- Calculate Remaining Useful Life (RUL).
- Perform exploratory data analysis.
- Perform feature engineering.
- Develop machine learning models for RUL prediction.
- Develop an LSTM model for sequential data.
- Compare model performance.
- Evaluate predictions using regression metrics.

## Dataset

The project uses the NASA C-MAPSS Turbofan Engine Degradation Simulation Dataset.

The dataset contains:

- Engine/Unit number
- Operational cycle
- 3 operational settings
- 21 sensor measurements

The dataset contains four subsets:

- FD001
- FD002
- FD003
- FD004

## Project Workflow

Turbofan Engine Sensor Data

↓

Data Preprocessing

↓

RUL Calculation

↓

Exploratory Data Analysis

↓

Feature Engineering

↓

Feature Scaling

↓

Random Forest / XGBoost / LSTM

↓

Performance Evaluation

↓

Model Comparison

↓

RUL Prediction

## Models Used

### 1. Random Forest

Random Forest Regression was implemented as a traditional machine learning approach for predicting RUL.

### 2. XGBoost

XGBoost Regression was implemented to capture nonlinear relationships between sensor measurements and Remaining Useful Life.

### 3. LSTM

Long Short-Term Memory (LSTM) was implemented because the dataset contains sequential sensor measurements across engine operational cycles.

LSTM helps capture temporal degradation patterns in the engine data.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- TensorFlow
- Keras
- Joblib
- Jupyter Notebook

## Evaluation Metrics

The models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

## Project Structure

```text
turbofan-rul-predictive-maintenance/
│
├── README.md
├── RUL_Prediction.ipynb
├── requirements.txt
│
├── models/
│   ├── random_forest.pkl
│   ├── xgboost_model.pkl
│   └── lstm_model.keras
│
└── results/
    ├── model_comparison.png
    ├── actual_vs_predicted.png
    └── training_loss.png
