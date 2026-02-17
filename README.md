# Credit Card Fraud Detection System
## Overview

This project implements a production-oriented machine learning pipeline for detecting fraudulent credit card transactions in a highly imbalanced dataset (284,807 transactions, ~0.17% fraud rate).

The objective is to design a robust binary classification system that prioritizes fraud detection sensitivity while controlling false positive rates — a critical trade-off in financial risk systems.

## Problem Characteristics

* Severe class imbalance

* High cost of false negatives (missed fraud)

* Operational cost associated with false positives

* Need for robust validation to avoid overestimated performance

Traditional accuracy is misleading in this context.
Model evaluation is centered around ROC-AUC and recall optimization.

## System Design
1. Data Strategy

* Stratified train/test split

* Stratified cross-validation

* Leakage prevention through proper pipeline structuring

2. Imbalance Handling

* Two approaches were evaluated:

* SMOTE (synthetic minority oversampling)

* Cost-sensitive learning (class weighting)

* Their impact on generalization performance was compared.

3. Models Implemented

* Regularized Logistic Regression (L2)

* XGBoost Classifier

Tree-based boosting was selected as the stronger performer for tabular fraud detection.

## Model Evaluation

Primary metrics:

* ROC-AUC

* Precision–Recall trade-off

* Confusion Matrix

* Threshold optimization using ROC curve analysis

* Decision threshold tuning was performed to maximize:

TPR - FPR


This improves fraud recall while maintaining operational feasibility.

## Engineering Considerations

* Modular ML pipeline design

* Reproducible training process

* Clean separation of preprocessing and modeling

* No data leakage across validation folds

* Optimized for structured tabular data

The project emphasizes reliability and validation integrity over superficial metric improvement.

## Technology Stack

* Python

* Scikit-learn

* XGBoost

* Imbalanced-learn

* Pandas / NumPy

* Matplotlib / Seaborn

## Key Insights

* ROC-AUC is significantly more informative than accuracy in imbalanced financial datasets.

* Cost-sensitive learning can outperform synthetic oversampling depending on model type.

* Threshold tuning materially affects fraud detection performance in deployment scenarios.

* Tree-based boosting models are highly effective for structured risk classification tasks.

## Potential Extensions

Bayesian hyperparameter optimization

SHAP-based model explainability

Real-time inference API deployment

Monitoring for model drift

## Author

Mahmoud
Machine Learning Engineer
Background in Mechatronics Engineering
