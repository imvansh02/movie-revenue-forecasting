# Movie Revenue Forecasting and Blockbuster Prediction

## Overview
PySpark and Tableau project predicting movie income and classifying blockbuster outcomes from budget, runtime, genre, release year, certificate, and origin-country data.

## Problem
Film stakeholders need early revenue and blockbuster estimates to support production, marketing, and release strategy decisions.

## Methods
- Preprocessed movie metadata using PySpark.
- Engineered classification and regression features.
- Compared Random Forest, XGBoost, and Logistic Regression style baselines.
- Built Tableau dashboards to explain budget-to-revenue patterns and market trends.

## Results
- Generated revenue prediction and blockbuster classification outputs.
- Created Tableau visualizations for business-friendly interpretation.

## Repository Structure

```text
README.md
notebooks/
data/
outputs/
tableau/
docs/
requirements.txt
```

## How To Run
Open `notebooks/Movie_Revenue_Forecasting.ipynb` and run it with PySpark available. Tableau visuals are in `tableau/` and screenshots/results are in `outputs/`.

## Future Improvements
- Move repeated modelling code into reusable Python scripts.
- Add cross-validation and model tracking.
- Deploy the model as a small Streamlit dashboard.
