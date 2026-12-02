# Breast Cancer Classification Using Machine Learning

## Overview

This project focuses on classifying breast cancer tumours as **Malignant** or **Benign** using machine learning techniques. It uses the Breast Cancer Wisconsin dataset and applies data preprocessing, exploratory data analysis, data visualization, and a Decision Tree classification model.

The objective is to explore tumour-related features and build a machine learning model that can classify cases based on the provided diagnostic measurements.

## Dataset

The project uses the Breast Cancer Wisconsin dataset, which contains **569 records** and 30 numerical diagnostic features.

The dataset includes:
- **Diagnosis:** Malignant (M) or Benign (B)
- **Mean features:** Measurements such as radius, texture, perimeter, area, smoothness, compactness, concavity, and symmetry.
- **Standard error features:** Measurement errors for tumour characteristics.
- **Worst features:** The largest or most significant values for the corresponding measurements.

The dataset contains:
- 357 benign cases
- 212 malignant cases

## Technologies and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Preprocessing
- Loaded the dataset using Pandas.
- Inspected dataset dimensions, columns, and data types.
- Removed columns containing missing values.
- Checked for missing values and examined the distribution of diagnosis labels.
- Converted diagnosis labels into numerical values for classification.

### 2. Exploratory Data Analysis
Performed exploratory analysis to understand the dataset and identify patterns in tumour characteristics.

Visualizations include:
- Diagnosis distribution using count plots.
- Violin plots to compare feature distributions across diagnoses.
- Box plots for selected tumour measurements.
- Correlation heatmaps to examine relationships between features.

### 3. Feature Preparation
- Separated the target variable (`diagnosis`) from the input features.
- Removed the patient ID and diagnosis columns from the feature set.
- Standardized the numerical features using `StandardScaler`.

### 4. Model Training
A Decision Tree Classifier was implemented using Scikit-learn.

The dataset was divided into:
- Training set: 80%
- Testing set: 20%

The train-test split used `random_state=0`.

### 5. Model Evaluation

The Decision Tree model was evaluated using accuracy, F1-score, confusion matrix, and classification report.

**Results from the uploaded notebook:**

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 91.23% |
| F1-Score | 92.31% |

**Confusion Matrix**

```text
[[44  3]
 [ 7 60]]
```

These results represent the evaluation on the notebook's test split.

## Key Learnings

- Data preprocessing and feature preparation for machine learning.
- Exploratory data analysis and statistical visualization.
- Understanding relationships between tumour characteristics.
- Applying feature standardization.
- Training and evaluating a Decision Tree classification model.
- Interpreting classification metrics and confusion matrices.

## Disclaimer

This project is an academic machine learning exercise. It is not a medical diagnostic tool and should not be used to make clinical decisions.
