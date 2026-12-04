# Predicting Online Shoppers' Purchasing Intentions

## Project Overview

This project explores how machine learning can be used to predict whether an online shopping session will result in a purchase based on visitor behavior and session characteristics.

Using the Online Shoppers Purchasing Intention Dataset, we train, optimize, and compare several classification models to identify which approach is most effective at predicting purchasing intentions.

**Course:** DS 4021 – Machine Learning  
**Data Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset)

The dataset contains 12,330 observations and is divided into an 80% training set and a 20% reporting set. The reporting set is reserved exclusively for final model evaluation.

## 1. Repository Structure

The repository is organized as follows:

```
├── README.md
├── Data/
│   ├── reporting_set.csv
│   └── training_set.csv
├── NOTEBOOKS/
│   ├── Ensemble_Methods.ipynb
│   ├── LogisticRegression_SVM.ipynb
│   └── NeuralNetwork.ipynb
└── .gitignore
```

- **Data:** Training and reporting datasets.
- **NOTEBOOKS:** Individual notebooks containing data preprocessing, model training, hyperparameter optimization, performance evaluation, visualizations, and interpretation of results.

## 2. Group Member Responsibilities

Each group member is responsible for independently training, optimizing, and evaluating their assigned models using the same training dataset and agreed-upon evaluation metrics.

| Group Member | Assignment | Assigned Models |
|---|---|---|
| Helen Bedsole | Student 1 | L2-Penalized Logistic Regression and Support Vector Machine (SVM) |
| Matt Benson | Student 2 | Two ensemble methods: one bagging-type model and one boosting-type model |
| Jason Chen | Student 3 | Neural Network implemented and trained in PyTorch |

The individual results will inform our final model selection before evaluation on the untouched reporting set.
