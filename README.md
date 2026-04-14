# SPICE Solar Revenue Intelligence Dashboard

## Project Overview
This project was developed for CMPT 3835: Work Integrated Learning II at NorQuest College. We built a machine learning dashboard to study solar production and daily revenue using SPICE solar data and Alberta electricity market data.

The goal of the project was to turn raw data into a practical decision-support tool. We cleaned and merged multiple datasets, explored production and revenue patterns, trained a Random Forest model, and deployed the final workflow in Streamlit.

## Problem Statement
SPICE had solar production data, but the raw files did not make it easy to understand trends, estimate revenue, or explain what was driving performance. Revenue was influenced by both solar output and market price, so a simple spreadsheet view was not enough.

We wanted to build one connected workflow that could:
- explore solar production patterns
- connect production and pool price to daily revenue
- predict daily revenue
- explain model outputs in a simple way
- provide an interactive dashboard for end users

## Solution
We built an end-to-end machine learning workflow and deployed it as a Streamlit dashboard.

Our workflow included:
- data cleaning and preprocessing
- exploratory data analysis
- feature engineering with lag and rolling features
- Random Forest regression for daily revenue prediction
- model evaluation using MAE, RMSE, and actual vs predicted results
- explainability using feature importance and dashboard explanation views
- deployment through a Streamlit dashboard

## Tools and Technologies
- Python
- pandas
- scikit-learn
- Streamlit
- Matplotlib
- Jupyter Notebook

## Repository Structure
- `app.py` – main Streamlit dashboard
- `SPICE_Lab3_Group-7.ipynb` – data cleaning and feature engineering notebook
- `modeling_lab4.py` – model training and evaluation script
- `data_outputs/` – metrics, predictions, and model output files
- `assets/` – screenshots and project charts

## Key Results
- Built a deployed dashboard for solar revenue intelligence
- Predicted daily revenue using a Random Forest model
- Showed how pool price and production both affect revenue
- Added explainability views to make the model easier to understand
- Combined modeling, dashboarding, and reporting into one project

## Live App
[SPICE Solar Revenue Dashboard](https://myappapp-yoenasnkm57a5a4nj9gqlx.streamlit.app/)

## Suggested Screenshots for README
- `assets/dashboard_overview.png`
- `assets/prediction_page.png`
- `assets/actual_vs_predicted_rf.png`
- `assets/top10_feature_importance_rf.png`

## Team Members
- Manoj Bhatta
- Parminder Singh
