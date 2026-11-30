# Heart Failure 30-Day Readmission Prediction

A Machine Learning classification project that predicts whether a heart-failure patient will be readmitted within 30 days of hospital discharge.

The project implements and compares three supervised Machine Learning algorithms: Logistic Regression, K-Nearest Neighbors (KNN), and Decision Tree.

## Project Overview

Hospital readmissions create challenges for healthcare providers, patients, and hospital resources. Early identification of patients who may be readmitted can help healthcare teams prioritize follow-up care and discharge planning.

The objective of this project is to build and evaluate classification models that predict 30-day heart-failure patient readmission using historical patient information.

## Project Objectives

- Explore and understand the healthcare dataset.
- Perform exploratory data analysis (EDA).
- Clean and preprocess patient information.
- Train three classification algorithms.
- Evaluate models using multiple performance metrics.
- Investigate overfitting and underfitting.
- Compare model performance and recommend the best-performing model.

## Dataset Description

The supplied dataset contains:

| Description | Value |
|---|---:|
| Total records | 12,000 |
| Total columns | 36 |
| Numerical predictor features | 30 |
| Categorical predictor features | 4 |
| Target variable | Readmitted_30_Days |

### Target Variable

`Readmitted_30_Days`

- 0: Not readmitted within 30 days.
- 1: Readmitted within 30 days.

### Target Distribution

| Class | Patients | Percentage |
|---|---:|---:|
| Not Readmitted | 8,400 | 70% |
| Readmitted | 3,600 | 30% |

The dataset is imbalanced, so accuracy alone is not sufficient to evaluate model performance.

**Dataset availability:** The original patient-level CSV is not included in this repository. Its redistribution rights have not been established. Obtain the dataset through an authorized source before running the notebook.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Machine Learning Models

### 1. Logistic Regression

Used as the baseline classification algorithm.

Parameters:
- C = 1.0
- max_iter = 1000
- solver = lbfgs

### 2. K-Nearest Neighbors (KNN)

Classifies patients based on the nearest observations in the training dataset.

Selected hyperparameters:
- Number of neighbors (K) = 11
- Weighting = Distance

Best cross-validation ROC-AUC: 0.90995

### 3. Decision Tree

Uses feature-based decision rules to classify patient readmission.

Selected hyperparameters:
- max_depth = 8
- min_samples_split = 2
- min_samples_leaf = 5
- ccp_alpha = 0.001

Best cross-validation ROC-AUC: 0.88666

## Data Preprocessing

The following preprocessing techniques were applied:

1. Checked missing values and duplicate records.
2. Separated input features and target variable.
3. Excluded the Patient_ID identifier.
4. Applied One-Hot Encoding to categorical features.
5. Applied StandardScaler to numerical features for Logistic Regression and KNN.
6. Used the original numerical feature scales for Decision Tree.
7. Created an 80:20 stratified train-test split.
8. Used preprocessing pipelines to fit transformations on training data only.

Random state: 42

## Model Performance Comparison

All three models were evaluated using the same testing dataset.

| Metric | Logistic Regression | KNN | Decision Tree |
|---|---:|---:|---:|
| Accuracy | **89.50%** | 85.12% | 83.88% |
| Precision | 85.24% | **86.82%** | 76.47% |
| Recall | **78.61%** | 59.44% | 66.81% |
| F1-score | **81.79%** | 70.57% | 71.31% |
| ROC-AUC | **95.62%** | 91.48% | 88.19% |

### Best Performing Model: Logistic Regression

Logistic Regression achieved the highest test accuracy, recall, F1-score, and ROC-AUC.

It also produced the fewest false-negative predictions among the three models.

Therefore, it was selected as the best overall model for this experiment.

KNN achieved the highest precision, but its recall was considerably lower.

## Model Visualizations

### 1. Target Class Distribution

![Target Distribution](03_Visualizations/Target_Distribution.png)

### 2. Confusion Matrix Comparison

![Confusion Matrices](03_Visualizations/All_Confusion_Matrices.png)

### 3. Model Performance Comparison

![Model Performance](03_Visualizations/Model_Performance_Comparison.png)

### 4. ROC Curve Comparison

![ROC Curves](03_Visualizations/ROC_Curve_Comparison.png)

### 5. Training vs Testing Performance

![Training vs Testing](03_Visualizations/Training_vs_Testing.png)

## Overfitting and Underfitting Analysis

Training and testing accuracy:

| Model | Training Accuracy | Testing Accuracy |
|---|---:|---:|
| Logistic Regression | 89.46% | 89.50% |
| KNN | 100.00%* | 85.12% |
| Decision Tree | 85.19% | 83.88% |

*The ordinary KNN training score is affected by the self-neighbor effect: a training observation can be its own nearest neighbor. Its Leave-One-Out evaluation produced 84.99% accuracy, compared with 85.12% on the test set.*

Logistic Regression demonstrated stable training and testing performance. Decision Tree also showed a relatively small accuracy gap.

## Repository Contents

- `Heart_Failure_30_Day_Readmission_Prediction.ipynb` — Complete project notebook.
- `03_Visualizations/` — Model evaluation graphs and visualizations.
- `04_Results/` — Model comparison results.
- `05_Final_Report/` — Final project documentation in PDF format.

## How to Run the Project

1. Obtain the dataset through an authorized source.
2. Open the Jupyter Notebook using Google Colab.
3. Upload the required CSV dataset when prompted.
4. Install the required Python libraries if they are not already available.
5. Execute the notebook cells in sequence.
6. Review the model evaluation results and visualizations.

Required libraries:

`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`

## Limitations

- The dataset contains an imbalanced target variable.
- Generalization to other hospitals and patient populations has not been established.
- The timing of clinical variables must be verified to avoid data leakage.
- External validation has not been performed.
- The default classification threshold of 0.5 may not be optimal for clinical use.

This project is an educational Machine Learning exercise and is not intended for clinical diagnosis or treatment decisions.

## Conclusion

Three supervised Machine Learning classification algorithms were trained and evaluated for predicting 30-day heart-failure readmission.

Based on the experimental results, Logistic Regression achieved the strongest overall performance, with 89.50% test accuracy and 95.62% ROC-AUC.

It was selected as the preferred model among the three evaluated algorithms. Further clinical validation would be required before any real-world deployment.

---

**Project Category:** Machine Learning | Healthcare Analytics | Classification

**Author:** Rishu Anand

## Project Files

| Resource | Link |
|---|---|
| Jupyter Notebook | [View Notebook](02_Notebook/Heart_Failure_30_Day_Readmission_Prediction.ipynb) |
| Final PDF Report | [View Report](05_Final_Report/Heart_Failure_Readmission_Report.pdf) |
| Editable Word Report | [View Word Report](05_Final_Report/Heart_Failure_Readmission_Report.docx) |
| Model Comparison Results | [View Results](04_Results/Model_Comparison.csv) |

## Project Visualizations

All project graphs are available in the `03_Visualizations` folder.

- Target Distribution
- Confusion Matrices
- Model Performance Comparison
- ROC Curve Comparison
- Training vs Testing Performance

## Author

**Rishu Anand**

B.Tech – Artificial Intelligence and Data Science

GitHub: [@anandrishu04](https://github.com/anandrishu04)
