

**Heart Disease Prediction Using CKKS Homomorphic Encryption.**

**Overview**

This repository contains the experimental implementation and evaluation of privacy-preserving heart disease prediction using Homomorphic Encryption (HE). The study investigates the feasibility of performing encrypted machine learning inference on clinical data while preserving predictive performance and patient privacy.

The implementation uses the CKKS scheme through TenSEAL to perform encrypted logistic regression inference on the UCI Cleveland Heart Disease dataset. The experiments compare plaintext and encrypted inference performance in terms of prediction accuracy, runtime overhead, scalability, and resource utilization.

This work forms part of the broader Privacy-Preserving AI Lab research initiative and supports the manuscript:

Toward Sustainable and Privacy-Preserving AI-Driven Healthcare: A Homomorphic Encryption Framework for Secure Clinical Prediction in Resource-Constrained Environments.

**Research Objective**

The primary objective of this experiment is to evaluate whether homomorphic encryption can enable secure clinical prediction without exposing sensitive patient data during inference.

Specifically, the study aims to:
\* Evaluate classification performance under plaintext and encrypted inference.
\* Measure runtime overhead introduced by CKKS encryption.
\* Assess scalability under increasing encrypted workloads.
\* Examine resource utilization during encrypted computation.
\* Determine the practicality of HE deployment in healthcare environments.

**Dataset**
UCI Cleveland Heart Disease Dataset
Source:
https://archive.ics.uci.edu/ml/datasets/heart+Disease

**Dataset Characteristics:**

\* Total records: 303
\* Cleaned records used: 297
\* Features: 13 clinical attributes
\* Target: Presence or absence of heart disease
\* Train-Test Split: 80:20

The dataset file used in this experiment is:

data/processed.cleveland.data

Machine Learning Model



The primary predictive model is:

\* Logistic Regression (Scikit-Learn)



Additional baseline comparison:

\* Random Forest Classifier



**Model evaluation metrics include:**

\* Accuracy

\* Precision

\* Recall

\* F1-Score

\* ROC-AUC

\* Confusion Matrix

**Homomorphic Encryption Configuration**

Encryption Library:

\* TenSEAL

Encryption Scheme:

\* CKKS (Cheon-Kim-Kim-Song)



**Typical Configuration:**

\* Polynomial modulus degree: 8192

\* Coefficient modulus chain suitable for encrypted inference

\* Global scale configured for approximate arithmetic operations



The encrypted inference workflow includes:

1\. Model training in plaintext.

2\. Feature vector encryption using CKKS.

3\. Encrypted inference execution.

4\. Decryption of prediction results.

5\. Comparison against plaintext predictions.



**Repository Structure**

data/

Contains raw and processed datasets used in the experiment.

notebooks/

Contains Jupyter notebooks implementing:

\* Plaintext model training

\* CKKS encrypted inference

\* Validation and benchmarking experiments

figures/

Contains generated experimental figures including:

\* Confusion Matrix

\* ROC Curve

\* Runtime Comparison

\* Scalability Analysis

results/

Contains numerical experimental outputs including:

\* Accuracy metrics

\* Runtime measurements

\* Scalability evaluations

\* Resource utilization statistics

requirements/

Contains environment configuration files required to reproduce the experiments.

runtime\_logs/

Reserved for execution logs and future benchmarking records.

**Key Experimental Findings**

Plaintext Logistic Regression

\* Accuracy: 86.67%

\* Precision: 83.33%

\* Recall: 83.33%

\* F1-Score: 83.33%

\* ROC-AUC: 0.9421


**CKKS Encrypted Inference**

\* Accuracy preserved at 86.67%

\* Decrypted prediction deviation approximately 6.05  10??

\* Successful encrypted inference without significant predictive degradation


**Runtime Analysis**

Single encrypted inference:

\* Encryption: \~0.014 s

\* Encrypted inference: \~0.044 s

\* Decryption: \~0.005 s

\* Total: \~0.063 s


**Scalability**

Batch runtime growth remained predictable as workload size increased, demonstrating the feasibility of encrypted inference for moderate-scale healthcare analytics environments.

**Reproducing the Experiment**

** Experimental Hardware**

The SustainHE-Med experiments were conducted on a low-resource local computing environment and a cloud-based validation environment.

** Local Environment**
- Intel Core i3 CPU
- 8 GB RAM
- Windows Operating System
- Python 3.x
- TenSEAL Library

** Cloud Environment**
- Google Colab CPU Runtime
- Python 3.x
- TenSEAL Library

The use of a lightweight Intel Core i3 platform demonstrates the feasibility of privacy-preserving healthcare inference in resource-constrained environments.

** Conda Environment**

Create the environment using:
conda env create -f requirements/environment.yml

Activate:
conda activate sustainhe
Pip Installation
Alternatively:
pip install -r requirements/requirements.txt
Execute Notebooks
Run the notebooks in the following order:
01\_plaintext\_heart\_disease.ipynb
03\_colab\_ckks\_validation.ipynb

**Citation**

If you use this repository in academic work, please cite the associated manuscript and acknowledge the Privacy-Preserving AI Lab research project.

**Author**

Dr Monday Jubrin Abdullahi, PhD
School of Technology
Woxsen University Hyderabad
India.








