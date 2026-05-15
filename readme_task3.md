# Heart Disease Classification

## Overview
This notebook is a machine learning project focused on predicting the presence of heart disease based on various patient metrics. It implements and evaluates classification models including Logistic Regression and Decision Tree Classifiers.

## Dataset
The project uses a dataset named `heart.csv` (loaded from `/content/sample_data/heart.csv`). It contains 1025 entries and 14 columns, including features like:
* `age`, `sex`
* `cp` (chest pain type)
* `trestbps` (resting blood pressure)
* `chol` (cholesterol)
* `target` (the class label)

## Libraries Used
The notebook utilizes the following libraries:
* **Data Processing & Visualization**: `pandas`, `numpy`, `matplotlib.pyplot`, `seaborn`
* **Machine Learning (scikit-learn)**: `train_test_split`, `StandardScaler`, `LogisticRegression`, `DecisionTreeClassifier`
* **Evaluation Metrics**: `accuracy_score`, `confusion_matrix`, `classification_report`, `roc_curve`, `roc_auc_score`

## Workflow
1.  **Environment Setup**: Importing all necessary data processing, visualization, and modeling libraries.
2.  **Data Loading & Inspection**: Loading the `heart.csv` dataset and displaying dataset info (data types, null counts) and descriptive statistics.
3.  **Preprocessing & Modeling**: Standardizing the data and training Logistic Regression and Decision Tree models.
4.  **Evaluation**: Assessing model performance using accuracy, ROC curves, and confusion matrices.