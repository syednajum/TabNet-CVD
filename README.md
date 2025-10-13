# 🫀 Heart Disease Prediction using Machine Learning

## Overview

This repository contains the code and data for a machine learning project focused on **predicting the presence of heart disease** in patients based on various clinical parameters. The project explores several classification algorithms, including **Logistic Regression**, **Support Vector Machines (SVC)**, and **Random Forest**, to identify the most effective model for this classification task.

The primary goal is to build an accurate and interpretable model that can assist in preliminary risk assessment.

---

## Dataset

The project utilizes the `heart_disease_data(1).csv` dataset, which contains 303 patient records and 14 features.

### Key Features:

| Feature | Description |
| :--- | :--- |
| `age` | Age in years |
| `sex` | Sex (1 = male; 0 = female) |
| `cp` | Chest pain type (4 values) |
| `trestbps` | Resting blood pressure (mm Hg) |
| `chol` | Serum cholestoral (mg/dl) |
| `thalach` | Maximum heart rate achieved |
| `exang` | Exercise induced angina (1 = yes; 0 = no) |
| `oldpeak` | ST depression induced by exercise relative to rest |
| `ca` | Number of major vessels (0-3) colored by fluoroscopy |
| **`target`** | **Presence of heart disease (1 = yes, 0 = no)** |

---

## Methodology and Models

The analysis is documented step-by-step in the **`Model_Trained(1).ipynb`** Jupyter Notebook.

### 1. Data Preprocessing
* **Missing Values:** The dataset was checked and found to have no missing values.
* **Data Splitting:** Features were separated from the target variable, and the data was split into training and testing sets (80% train, 20% test).
* **Feature Scaling:** All numerical features were standardized using `StandardScaler` to ensure optimal performance for distance-based algorithms like SVC.

### 2. Models Evaluated
The following classification models were trained and compared:
* **Logistic Regression** (Baseline Linear Model)
* **Support Vector Classifier (SVC)**
* **Random Forest Classifier** (Ensemble Method)
* **TabNet** (A high-performance deep tabular learning model)

---

## Results

After training and evaluation, **TabNet** demonstrated the strongest performance on the test set among all the models:

| Model | Accuracy | F1-Score |
| :--- | :--- | :--- |
| Logistic Regression | 85.2% | 0.86 |
| Random Forest Classifier | 83.6% | 0.84 |
| SVC | 82.0% | 0.82 |
|**TabNet** | **88.5%** | **0.88** |

The notebook includes detailed classification reports and confusion matrices for a comprehensive view of model performance.

---

## How to Run the Code

To run this project locally, you'll need Python and a few common libraries.

### Prerequisites

You can install the necessary libraries using `pip`:

```bash```
pip install pandas numpy matplotlib seaborn scikit-learn shap pytorch-tabnet torch

## Steps
1. Clone the repository:
   ```bash
   git clone [https://github.com/syednajum/TabNet-CVD]
   cd [TabNet-CVD]
2. Ensure Data Placement: Place the` heart_disease_data(1).csv` file in the correct path as referenced in the notebook.
3. Launch Jupyter:
   ```bash
   jupyter notebook
4. Open the Notebook: Open `Model_Trained(1).ipynb` and run all cells sequentially.
   
---
Feel free to star the repository if you find this project helpful! Contributions and feedback are welcome.
