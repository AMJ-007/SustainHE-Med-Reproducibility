# SustainHE-Med

1. Overview
2. Repository Structure
3. Datasets
4. Experimental Environment
5. How to Reproduce Results
6. Expected Outputs
7. Citation
8. License
9. Contact

# SustainHE-Med

![SustainHE-Med Framework](figures/framework_overview.png)

## Secure and Privacy-Preserving AI-Driven Healthcare using Homomorphic Encryption

**Official implementation and reproducibility repository for SustainHE-Med**, a secure, privacy-preserving, and sustainable healthcare inference framework based on CKKS homomorphic encryption for clinical prediction in resource-constrained environments.

This repository accompanies the manuscript:

> **Toward Secure and Privacy-Preserving AI-Driven Healthcare: A Sustainable Homomorphic Encryption Framework for Clinical Prediction in Resource-Constrained Environments**

# Overview

SustainHE-Med is a lightweight privacy-preserving machine learning framework designed for secure clinical prediction using **Cheon–Kim–Kim–Song (CKKS) Homomorphic Encryption**. The framework enables encrypted inference without exposing sensitive patient data and demonstrates practical deployment on modest computing platforms.

The repository provides all experimental materials required to reproduce the principal results reported in the accompanying manuscript, including datasets (or dataset links), notebooks, experimental outputs, figures, and runtime analyses.

# Repository Structure

SustainHE-Med/
│
├── Heart-Disease-CKKS/
│
├── Stroke-Prediction-CKKS/
│
├── docs/
│
├── figures/
│
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
└── environment.yml

# Experimental Components

## Heart Disease Experiment

* Plaintext Logistic Regression baseline
* CKKS encrypted inference
* Numerical consistency evaluation
* Runtime benchmarking
* Scalability analysis
* CPU and memory utilisation
* Cross-platform validation

## Stroke Prediction Experiment

* Stroke prediction preprocessing
* Logistic Regression baseline
* CKKS encrypted inference
* Performance evaluation
* Runtime analysis
* Experimental result consolidation

# Experimental Environment

Programming Language

* Python 3

Major Libraries

* TenSEAL
* Microsoft SEAL
* Scikit-learn
* NumPy
* Pandas
* Matplotlib


#Experimental Environment

The SustainHE-Med framework was evaluated on both a local computing platform and a cloud-based platform to assess deployment feasibility and cross-platform reproducibility.

Local Platform
Component	Specification
Computer	HP Pentium system with Intel® Core™ i3 CPU and 8 GB RAM
Processor	Intel® Core™ i3 CPU
Memory	8 GB RAM
Operating System	Windows
Python Version	Python 3.11

Cloud Platform:
Component:		Specification:
Platform			Google Colab
Runtime			CPU Runtime
Python Version		Python 3.11

Software Environment:
The experiments were implemented in Python using TenSEAL, Microsoft SEAL, Scikit-learn, NumPy, Pandas, Matplotlib, Psutil, and UCIMLRepo. The required software dependencies are listed in requirements.txt and environment.yml.

The use of both the local HP laptop and Google Colab CPU enabled the evaluation of encrypted clinical inference under modest computing resources while verifying cross-platform reproducibility.

# Datasets:
The experiments utilise two publicly available healthcare datasets.

1. UCI Heart Disease Dataset
2. Healthcare Stroke Prediction Dataset

Please refer to the dataset documentation within each experiment folder for access information and licensing conditions.

# Reproducing the Experiments

## Heart Disease
Navigate to

Heart-Disease-CKKS/notebooks/

Run
01_heart_ckks_pipeline.ipynb

Optional cross-platform validation

03_cross_platform_validation.ipynb

## Stroke Prediction

Stroke-Prediction-CKKS/notebooks/
Run

02_stroke_ckks_pipeline.ipynb

# Expected Outputs
Running the notebooks reproduces the experimental outputs reported in the manuscript, including:

* Predictive performance metrics
* CKKS encrypted inference results
* Runtime measurements
* Scalability analyses
* Resource utilisation statistics
* Confusion matrices
* ROC curves
* CSV summary files

# Citation

If you use this repository in your research, please cite the accompanying journal article.

The repository citation metadata is provided in `CITATION.cff`.# License

This repository is distributed under the license provided in the `LICENSE` file.

# Contact

**Dr. Monday Jubrin Abdullahi**

School of Technology
Woxsen University
Hyderabad, India

For questions regarding the implementation or the accompanying publication, please contact the corresponding author.
