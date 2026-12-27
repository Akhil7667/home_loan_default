# Home Loan Default Prediction (PRCP-1006)

A credit risk classification project that predicts whether a loan applicant is likely to default on a home loan, built by integrating and modeling seven relational banking datasets.

## Problem Statement

Financial institutions face significant credit risk when approving home loans. Many applicants have insufficient or non-traditional credit histories, making it difficult to assess repayment reliability. This project aims to build a robust machine learning classification pipeline to accurately identify high-risk applicants and minimize potential loan defaults.

## Dataset Overview

The solution combines **seven relational banking datasets** linked by applicant and loan identifiers:
* **Primary Application Data:** Client demographics, income, loan amount, annuity, and the binary target variable (`TARGET`: `1` for default / payment difficulties, `0` for repaid on time).
* **Credit Bureau Records:** Historical credits reported to other financial institutions and their monthly balances.
* **Previous Applications & Repayment History:** Prior loan requests, point-of-sale/cash loan balances, credit card balances, and installment payment records.

*(Update this section with the exact filenames present in your repository.)*

## Project Workflow

1. **Data Exploration & Integration**
   * Loaded and inspected all seven relational tables.
   * Aggregated one-to-many historical tables at the applicant level and merged them into a unified modeling dataset.
2. **Data Cleaning & Preprocessing**
   * Handled missing values and outliers across numerical and categorical features.
   * Encoded categorical variables and scaled numerical features where required.
3. **Feature Engineering**
   * Created domain-specific financial ratios (e.g., credit-to-income, annuity-to-income, employment-to-age ratios) and historical repayment behavior features.
4. **Handling Class Imbalance**
   * Addressed the imbalanced default target distribution using appropriate sampling/weighting strategies.
5. **Model Training & Evaluation**
   * Trained and compared multiple classification algorithms using stratified validation.
   * Evaluated models using **ROC-AUC**, **Precision**, **Recall**, **F1-Score**, and **Confusion Matrix**.

## Tech Stack

* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-learn
* **Environment:** Jupyter Notebook

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Akhil7667/home_loan_default.git](https://github.com/Akhil7667/home_loan_default.git)
   cd home_loan_default
   
