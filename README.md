# Predicting Online Shopper Purchases from Browsing Behavior

DS 4021: Machine Learning | University of Virginia  
Fall 2026

## Project Overview

This project investigates the extent to which browsing behavior can be used to predict purchasing decisions during online shopping sessions. Using the Online Shoppers Purchasing Intention Dataset, five classification models were developed, optimized, and compared to identify the model most effective at predicting purchasing behavior.

The dataset contains 12,330 observations and 17 predictor variables. It was divided into an 80% training set and a 20% reporting set, with the reporting set reserved exclusively for final model evaluation.

**Data Source:** [Online Shoppers Purchasing Intention Dataset – UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset)

## 1. Software and Platform

- **Programming Language:** Python
- **Development Environment:** Jupyter Notebook
- **Python Packages:**
  - pandas
  - numpy
  - scikit-learn
  - matplotlib
  - seaborn
  - torch (PyTorch)

| Group Member | Python Version | Operating System |
|---|---|---|
| Helen Bedsole | 3.13.5 | macOS 15.6.1 (ARM64) |
| Matthew Benson | 3.13.2 | Windows 11 (x64) |
| Jason Chen | 3.12.2 | macOS Tahoe 26.6.2 |

## 2. Repository Structure

The repository contains the datasets, descriptive analysis, individual modeling notebooks, final reporting-set evaluation, and final report.

```
Final_Project_DS4021/
├── .gitignore
├── README.md
├── Data/
│   ├── reporting_set.csv
│   └── training_set.csv
├── NOTEBOOKS/
│   ├── EDA.ipynb
│   ├── Ensemble_Methods.ipynb
│   ├── Final_Reporting_Set_Evaluation.ipynb
│   ├── LogisticRegression_SVM.ipynb
│   └── NeuralNetwork.ipynb
├── OUTPUT/
│   ├── eda_01_class_balance.png
│   ├── eda_02_numeric_distributions.png
│   ├── eda_03_pagevalues.png
│   ├── eda_04_rates_time_and_visitor.png
│   ├── eda_05_rates_traffictype.png
│   ├── eda_06_rates_browser_os_region.png
│   ├── eda_07_spearman_correlations.png
│   ├── eda_08_feature_pairs.png
│   ├── eda_09_single_feature_auc.png
│   ├── eda_table_numeric_summary.csv
│   └── eda_table_purchase_rates.csv
└── final_report.pdf
```

### Folder and File Descriptions

- **Data/**: Contains the training dataset used for model development and the held-out reporting dataset used for final model evaluation.
- **NOTEBOOKS/**: Contains the descriptive analysis, individual modeling notebooks, and final reporting-set evaluation.
  - **EDA.ipynb:** Exploratory visualizations and descriptive statistics.
  - **Ensemble_Methods.ipynb:** Development and optimization of Random Forest and Gradient Boosting models.
  - **Final_Reporting_Set_Evaluation.ipynb:** Comparison of optimized models, selection of the final model, and evaluation on the held-out reporting set.
  - **LogisticRegression_SVM.ipynb:** Development and optimization of L2-penalized Logistic Regression and Support Vector Machine models.
  - **NeuralNetwork.ipynb:** Development and optimization of a feed-forward neural network implemented in PyTorch.
- **OUTPUT/**: Figures (PNG) and summary tables (CSV) exported by EDA.ipynb. All other outputs are displayed inline within the notebooks.
- **final_report.pdf**: Final report summarizing the research question, methodology, results, and discussion.

## 3. Group Member Responsibilities

Each group member was responsible for independently developing and optimizing their assigned models using the same training dataset and common evaluation metrics.

| Group Member | Assignment | Assigned Models |
|---|---|---|
| Helen Bedsole | Student 1 | L2-penalized Logistic Regression and Support Vector Machine (SVM) | 
| Matthew Benson | Student 2 | Random Forest and Gradient Boosting | 
| Jason Chen | Student 3 | Feed-forward Neural Network (PyTorch) | 

The individual model results were compared using cross-validation performance to select the final model for evaluation on the held-out reporting set.
