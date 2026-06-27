# Experimental Protocol

## SustainHE-Med Experimental Reproducibility Protocol

### Overview

This document describes the experimental workflow used to evaluate the **SustainHE-Med** framework presented in the accompanying manuscript:

> **Toward Secure and Privacy-Preserving AI-Driven Healthcare: A Sustainable Homomorphic Encryption Framework for Clinical Prediction in Resource-Constrained Environments**

The objective is to enable independent researchers to reproduce the principal experimental results reported in the manuscript.

# Experimental Workflow

The experimental pipeline consists of the following stages:

1. Dataset acquisition
2. Data preprocessing
3. Plaintext Logistic Regression model training
4. CKKS Homomorphic Encryption parameter generation
5. Encrypted clinical inference
6. Performance evaluation
7. Runtime benchmarking
8. Scalability analysis
9. Resource utilisation analysis
10. Cross-platform validation

# Datasets

Two publicly available healthcare datasets were used.

## 1. UCI Heart Disease Dataset

Purpose:

* Evaluation of encrypted clinical prediction for heart disease diagnosis.

## 2. Healthcare Stroke Prediction Dataset

Purpose:

* Evaluation of encrypted stroke-risk prediction under class-imbalanced conditions.

The datasets should be obtained from their respective public sources and placed in the corresponding dataset folders before executing the notebooks.

# Machine Learning Model

The predictive model used throughout the experiments is:

* Logistic Regression

The same trained model parameters are used for both plaintext inference and CKKS-encrypted inference to facilitate direct comparison.

# Homomorphic Encryption Configuration

Encrypted inference is implemented using the Cheon–Kim–Kim–Song (CKKS) homomorphic encryption scheme through the TenSEAL library.

The encrypted inference stage performs computation directly on encrypted feature vectors without exposing plaintext patient information.

# Evaluation Metrics

The following evaluation metrics are reported.

## Predictive Performance

* Accuracy
* Precision
* Recall
* F1-score

## Encryption Validation

* Numerical consistency between plaintext and encrypted inference

## Computational Performance

* Encryption runtime
* Encrypted inference runtime
* Runtime scalability
* CPU utilisation
* Memory utilisation

# Experimental Platforms

## Local Platform

* HP Laptop
* Intel® Core™ i3 Processor
* 8 GB RAM
* Windows Operating System
* Python 3.11

## Cloud Platform

* Google Colab CPU Runtime

Experiments were executed on both platforms to evaluate deployment feasibility and verify cross-platform reproducibility.

# Software Environment

The experiments were implemented using:

* Python 3.11
* TenSEAL
* Microsoft SEAL
* NumPy
* Pandas
* Scikit-learn
* Matplotlib
* Psutil
* UCIMLRepo

The complete software dependencies are provided in:

* `requirements.txt`
* `environment.yml`

# Reproducing the Experiments

## Heart Disease Experiment

Execute:

Heart-Disease-CKKS/notebooks/01_heart_ckks_pipeline.ipynb

Optional cross-platform validation:

Heart-Disease-CKKS/notebooks/03_cross_platform_validation.ipynb

## Stroke Prediction Experiment

Execute:

Stroke-Prediction-CKKS/notebooks/02_stroke_ckks_pipeline.ipynb

# Expected Outputs

Successful execution of the notebooks produces:

* Performance metrics
* CKKS encrypted inference results
* Runtime statistics
* Scalability measurements
* CPU and memory utilisation statistics
* Confusion matrices
* ROC curves
* CSV summary files

These outputs correspond to the experimental results reported in the accompanying manuscript.

# Reproducibility Statement

The repository has been organised to promote transparent and reproducible research. The notebooks, software environment specifications, datasets (or dataset references), figures, and experimental outputs collectively enable independent verification of the principal findings reported for the SustainHE-Med framework.
