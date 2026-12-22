# OULAD Student Performance Prediction

## Project Overview

This project aims to predict student academic performance using the Open University Learning Analytics Dataset (OULAD).

The project combines data preprocessing, exploratory data analysis, feature engineering, machine learning classification models, and an interactive Power BI dashboard.

## Project Objectives

- Analyze student demographic and academic information.
- Explore student engagement with online learning materials.
- Predict student final outcomes using early-course information.
- Compare different machine learning classification models.
- Present insights and model evaluation results through Power BI.

## Dataset

The project uses the Open University Learning Analytics Dataset (OULAD).

Dataset source: https://analyse.kmi.open.ac.uk/open_dataset

The dataset includes student information, registrations, assessments, courses, and virtual learning environment activity.

## Machine Learning

The target variable is `final_result`, with four classes:

- Distinction
- Pass
- Fail
- Withdrawn

The models evaluated include:

- Random Forest
- XGBoost
- LightGBM
- Logistic Regression

XGBoost was selected based on its validation Macro F1 performance and its ability to identify different student outcome classes.

### Final XGBoost Test Results

| Metric | Result |
|---|---:|
| Accuracy | 63.00% |
| Macro F1 | 54.21% |

## Power BI Dashboard

The dashboard contains four main pages:

1. Student Overview
2. Student Engagement Analysis
3. Assessment & Academic Performance
4. Machine Learning Results

## Repository Structure

- `data/`: Dataset documentation and selected data files.
- `notebooks/`: Data cleaning, analysis, feature engineering, and ML notebooks.
- `models/`: Saved trained model.
- `powerbi/`: Power BI dashboard and screenshots.
- `reports/`: Exported evaluation metrics and prediction results.
- `src/`: Reusable Python scripts.

## Team

This project was developed collaboratively. See the repository contributors for team members.

## Tools & Technologies

Python, Pandas, NumPy, Scikit-learn, XGBoost, LightGBM, Jupyter Notebook, Google Colab, Power BI, Git, and GitHub.
