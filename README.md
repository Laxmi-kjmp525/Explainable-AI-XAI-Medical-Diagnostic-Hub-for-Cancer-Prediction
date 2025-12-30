# Explainable AI (XAI) Medical Diagnostic Hub for Cancer Prediction

This project features an interactive XAI dashboard built with Streamlit, LIME, and SHAP to provide transparent diagnostic predictions for breast cancer.

## Project Overview
The goal of this project is to address the "black box" problem in medical AI by providing clear, visual evidence for model predictions. Using a Random Forest classifier, the system identifies whether a tumor is Malignant or Benign and explains the biological markers driving that decision.

## Technical Highlights
* **Overall Model Accuracy**: Achieved a 96% accuracy rate across the test dataset.
* **Individual Case Confidence**: Demonstrated a 92% AI confidence score for specific patient instances.
* **Local Interpretability (LIME)**: Provides a breakdown of feature influence for single patient cases to assist in clinical validation.
* **Global Interpretability (SHAP)**: Identifies key global predictors such as radius_mean and texture_mean across all 569 patients.

## Dataset
* **Source**: Breast Cancer Wisconsin (Diagnostic) Dataset.
* **Volume**: 569 patient records with 30 biological features.
* **Target Variable**: Diagnosis (Malignant or Benign).

## Technology Stack
* **Framework**: Streamlit (Dashboard UI).
* **Core Algorithm**: Random Forest Classifier (100 estimators).
* **XAI Engines**: LIME (Local Explanations) and SHAP (Global Importance).
* **Data Processing**: Scikit-Learn, Pandas, NumPy.

## Core Functionality
### Local Patient Focus (LIME)
The LIME integration allows users to select a specific patient (e.g., Index 113) and see which specific measurements pushed the model toward a Malignant or Benign result.



### Global System Trends (SHAP)
The SHAP beeswarm plot visualizes the distribution of feature impacts across the entire dataset, helping researchers understand which variables are the most reliable indicators of cancer.



## Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/Laxmi-kjmp525/Explainable-AI-XAI-Medical-Diagnostic-Hub-for-Cancer-Prediction.git](https://github.com/Laxmi-kjmp525/Explainable-AI-XAI-Medical-Diagnostic-Hub-for-Cancer-Prediction.git)




   Install the required libraries:

Bash

pip install -r requirements.txt
Run the application:

Bash

streamlit run app.py
Conclusion
By integrating a 96% accurate predictive model with real-time explainability, this project demonstrates a viable path for deploying AI in high-stakes medical environments where transparency is essential for patient safety.
