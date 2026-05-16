# ChurnAI Enterprise: Customer Intelligence Platform

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)

## Overview
ChurnAI Enterprise is a production-grade machine learning platform designed to identify high-risk customer segments and predict churn with high precision. By leveraging advanced ensemble learning and automated feature engineering, this platform provides actionable intelligence to protect recurring revenue and optimize retention strategies.

## Features
- **Predictive Intelligence**: High-sensitivity CatBoost engine optimized for Recall and F1-Score.
- **Enterprise Dashboard**: Professional SaaS-inspired interface for executive-level business overview.
- **Automated Risk Profiling**: Real-time risk categorization (Stable to Critical) based on individual customer parameters.
- **Leakage-Free Pipeline**: Industry-standard ML architecture with stratified cross-validation and in-fold SMOTE imbalance handling.
- **Tactical Recommendations**: Automated retention suggestions driven by customer-specific risk factors.

## Machine Learning Engineering
The platform is built on a robust ML foundation designed for real-world business deployment:

### 1. Ensemble Pipeline
The core engine utilizes a **CatBoost Classifier**, a high-performance gradient-boosting ensemble optimized for categorical data handling and robust generalization. The model was tuned across 40 trials using **Bayesian Optimization** (Optuna) to maximize both Recall and F1-Score.

### 2. Feature Engineering & Selection
Beyond raw data, the system engineers 6 custom behavioral and financial indicators:
- **Monthly-to-Total Ratio**: Detection of sudden billing velocity changes.
- **Tenure-Monthly Interaction**: Capturing the combined effect of loyalty and spend.
- **Service Density**: Quantifying the customer's overall service ecosystem.
- **Behavioral Flags**: Identification of critical segments like Month-to-Month contracts and Fiber Optic users.

### 3. Class Imbalance Handling
To combat the historical minority of churn cases (approx. 26% of the dataset), the pipeline integrates **SMOTE** (Synthetic Minority Over-sampling Technique) strictly within the cross-validation folds to prevent data leakage while ensuring the model learns minority patterns effectively.

### 4. Decision Threshold Optimization
Instead of a default 0.5 probability cutoff, the system employs a **Calibrated Decision Boundary** optimized via Precision-Recall curves. This ensures the model captures the maximum possible churners while maintaining business-viable precision.

### 5. Production Training Pipeline (`advanced_ml.py`)
The repository includes a standalone, optimized training script (`advanced_ml.py`) that encapsulates the entire backend engineering workflow:
- Automated preprocessing and feature engineering.
- Stratified 5-fold cross-validation for stability verification.
- Decision boundary optimization via Precision-Recall curves.
- Automated artifact versioning and persistence.

## Tech Stack
- **Languages**: Python
- **Libraries**: Pandas, NumPy, Scikit-learn, CatBoost, imbalanced-learn
- **UI Framework**: Streamlit
- **Persistence**: Joblib
- **Visualization**: Matplotlib, Seaborn

## Model Performance
Optimized for high-sensitivity detection to minimize missed retention opportunities.

| Metric | Score |
| :--- | :--- |
| **Accuracy** | 78.0% |
| **Recall (Sensitivity)** | **72.7%** |
| **F1-Score** | **0.64** |
| **ROC-AUC** | 0.84 |

## Dashboard Preview & Visuals

### Dashboard Screenshot
![Dashboard Screenshot](assets/screenshots/overview.png)
*(Placeholder: Replace with your actual dashboard screenshot)*

### Prediction Lab Screenshot
![Prediction Lab Screenshot](assets/screenshots/prediction.png)
*(Placeholder: Replace with your actual prediction lab screenshot)*

### ROC Curve Screenshot
![ROC Curve Screenshot](plots/pr_curve.png)
*(Placeholder: Using generated PR/ROC curve)*

### Model Comparison Screenshot
![Model Comparison Screenshot](plots/ensemble_confusion_matrix.png)
*(Placeholder: Using generated confusion matrix)*

## Installation & Setup Guide (Beginner Friendly)

### Step 1: Navigate to the Project Folder
Before running any commands, open your terminal (Command Prompt, PowerShell, or Terminal) and navigate to the project directory:
```bash
cd "c:\Users\adity\Downloads\churn-analysis-prediction-main\churn-analysis-prediction-main"
```

### Step 2: Install Required Libraries
Install all the necessary Python packages using the `requirements.txt` file:
```bash
pip install -r requirements.txt
```
*Note: If you get a permission error, try `pip install --user -r requirements.txt`.*

### Step 3: Run the Streamlit Application
**Crucial:** Do NOT run the app using `python app.py`. Streamlit apps must be launched using the `streamlit run` command:
```bash
streamlit run app.py
```

### Troubleshooting
If you see `ModuleNotFoundError: No module named 'streamlit'`, it means the installation in Step 2 did not complete successfully or you are using a different Python environment. Make sure to run `pip install -r requirements.txt` again.

## Project Architecture
```text
├── app.py                      # Main production dashboard
├── advanced_ml.py              # Automated training & optimization pipeline
├── utils/
│   ├── helpers.py              # Centralized feature engineering
│   └── inference.py            # High-performance prediction engine
├── models/
│   └── churn_model_v3.joblib   # Persisted production artifacts
├── data/
│   └── Telco-Customer-Churn.csv # Customer intelligence dataset
└── assets/screenshots/         # Platform UI previews
```

## Business Insights
- **Contract Volatility**: Month-to-month contracts are the strongest predictor of attrition.
- **Service Synergy**: Absence of Tech Support and Online Security correlates highly with increased churn risk.
- **Stability Threshold**: Customers exceeding 12 months of tenure show significantly higher loyalty indicators.

## Author
Developed by **Aditya Hadagalle**.
