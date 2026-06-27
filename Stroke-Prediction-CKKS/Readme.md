

# Stroke-Prediction-CKKS

## Overview

This experiment evaluates privacy-preserving clinical stroke prediction using Homomorphic Encryption (HE) based on the CKKS scheme.

The objective is to compare plaintext machine learning inference against encrypted inference while preserving patient privacy during prediction.

The study forms part of the Privacy-Preserving AI Lab research repository.

## Dataset

Stroke Prediction Dataset

Records: 5,110

Target Variable:

* Stroke (0 = No Stroke, 1 = Stroke)

Features include:

* Gender
* Age
* Hypertension
* Heart Disease
* Marital Status
* Work Type
* Residence Type
* Average Glucose Level
* BMI
* Smoking Status

## Experimental Workflow

1. Dataset preprocessing and feature engineering.
2. Class balancing using Logistic Regression with class weights.
3. Plaintext model training and evaluation.
4. CKKS encrypted inference validation.
5. Runtime and resource utilization analysis.
6. Comparison between plaintext and encrypted predictions.

## Repository Structure

```text
Stroke-Prediction-CKKS/
├── data/
├── figures/
├── notebooks/
├── requirements/
├── results/
├── runtime_logs/
└── README.md

## Notebook

stroke_prediction_he.ipynb

Contains:

* Data preprocessing
* Logistic Regression training
* CKKS encrypted inference
* Performance evaluation

## Figures

* plaintext_confusion_matrix.png
* plaintext_roc_curve.png
* plaintext_vs_he_runtime.png
* runtime_scalability_curve.png

## Results

Generated CSV files include:

* master_experiment_summary.csv
* plaintext_vs_ckks_metrics.csv
* random_forest_vs_logistic_regression.csv
* resource_utilization.csv
* stroke_plaintext_vs_ckks_metrics.csv

## Key Findings

Plaintext Logistic Regression:

* Accuracy: 75.05%
* Precision: 16.84%
* Recall: 79.03%
* F1-Score: 27.76%
* ROC-AUC: 85.30%

Encrypted CKKS inference demonstrated feasibility for privacy-preserving stroke prediction with acceptable performance degradation.

## Environment

Conda Environment:

sustainhe

Files:

* environment.yml
* requirements.txt

## Research Context

Privacy-Preserving AI Lab

Research Themes:

* Homomorphic Encryption
* Privacy-Preserving Machine Learning
* Secure Healthcare Analytics
* Encrypted Inference
* Responsible AI

Author:

Dr Monday Jubrin Abdullahi
Woxsen University
Hyderabad, India







