# Predicted-2-Year-Survival-Probability-for-HIV-Patients-in-Bangkok-Hospital
The study uses secondary data from HIV/AIDS patient treatment records collected during 2021–2022. Statistical analysis, machine learning, and survival analysis techniques are applied to identify important factors associated with patient mortality and analyze survival probability over time.

## Objectives

- To explore patient characteristics and their relationship with mortality.
- To identify important variables associated with patient mortality.
- To estimate survival probabilities over time.
- To analyze factors associated with mortality risk using Cox Proportional Hazards Regression.
- To evaluate classification model performance using a Confusion Matrix.

## Dataset

- **Data Source:** Secondary data from HIV/AIDS patient treatment records.
- **Study Period:** 2021–2022
- **Initial Sample Size:** 10,050 patients
- **Final Sample Size:** 10,047 patients

### Variables

**Dependent Variable**
- `Died`: Patient mortality status (Not Died / Died)

**Independent Variables**

| Variable | Description |
|---|---|
| `sex` | Biological sex (Male / Female) |
| `age_group` | Age groups (15–24, 25–49, ≥50 years) |
| `lregimen_group` | Antiretroviral treatment regimen (DTG, NNRTI, PI, Other) |
| `cd4lt_group` | CD4 cell count group (≤500, >500) |
| `cd4bl_group` | Baseline CD4 count (<200, 200–349, 350–499, ≥500, Unknown) |
| `vly1_group` | Viral load group (1–999, ≥1000, Undetectable) |
| `infect_phase` | HIV infection stage (Asymptomatic HIV, Symptomatic HIV, AIDS, Unknown) |

## Methodology

### 1. Random Forest Regressor
Used to identify important variables (Feature Importance) for predicting patient mortality based on Mean Decrease in Impurity (MDI).

### 2. Variance Inflation Factor (VIF)
Used to examine multicollinearity among independent variables.

### 3. Wilcoxon Rank-Sum Test
Used to compare the distributions of numerical variables between two groups.

### 4. Pearson Chi-Square Test
Used to examine associations between categorical variables.

### 5. Kaplan–Meier Estimator
Used to estimate survival probabilities over time and visualize survival curves.

### 6. Log-Rank Test
Used to compare survival distributions across different patient groups.

### 7. Cox Proportional Hazards Regression
Used to investigate the relationship between patient characteristics and mortality risk over time.

The analysis includes:
- Hazard Ratio (HR)
- 95% Confidence Interval (CI)
- p-value
- Proportional Hazards Assumption

### 8. Confusion Matrix
Used to evaluate the performance of the classification model in predicting patient mortality status (Died / Not Died).

Evaluation metrics include:
- Accuracy
- Precision
- Recall (Sensitivity)
- Specificity
- F1-Score

## Project Workflow

1. **Data Preparation** – Collect, clean, and preprocess HIV patient data.
2. **Exploratory Data Analysis (EDA)** – Explore patient characteristics and examine variable distributions.
3. **Feature Importance Analysis** – Apply Random Forest to identify important variables associated with patient mortality.
4. **Multicollinearity Assessment** – Use Variance Inflation Factor (VIF) to examine multicollinearity among independent variables.
5. **Statistical Hypothesis Testing** – Apply Wilcoxon Rank-Sum Test and Pearson Chi-Square Test to examine differences and associations between variables.
6. **Survival Probability Estimation** – Use the Kaplan–Meier Estimator to estimate survival probabilities over time.
7. **Survival Curve Comparison** – Apply the Log-Rank Test to compare survival distributions across patient groups.
8. **Survival Risk Analysis** – Apply Cox Proportional Hazards Regression to investigate factors associated with mortality risk using Hazard Ratios.
9. **Model Evaluation** – Evaluate classification performance using a Confusion Matrix, Accuracy, Precision, Recall, Specificity, and F1-Score.
10. **Results Interpretation** – Interpret statistical findings, survival patterns, and model performance.

## Key Findings

According to the Log-Rank Test results, all seven patient characteristics showed statistically significant differences in survival distributions (p < 0.05).

Key observations from the Kaplan–Meier survival curves:

- **Sex:** Male patients showed higher estimated survival probabilities than female patients.
- **Age:** Patients aged 50 years and above showed lower survival probabilities compared with younger groups.
- **Treatment Regimen:** The DTG-based regimen showed the highest estimated survival probability.
- **CD4 Count:** Patients with higher CD4 counts generally showed higher survival probabilities.
- **Baseline CD4:** Patients with baseline CD4 counts below 200 showed lower survival probabilities.
- **Viral Load:** Patients with viral load levels of 1–999 showed higher estimated survival probabilities than other groups.
- **Infection Stage:** Patients with Symptomatic HIV showed lower estimated survival probabilities.

## Model Evaluation

The classification model is evaluated using a Confusion Matrix to assess its ability to predict patient mortality status.
The evaluation focuses on Precision, Recall, Specificity, and F1-Score in addition to Accuracy, due to the imbalanced distribution of mortality outcomes.

For Cox Regression, survival model performance can additionally be evaluated using the Concordance Index (C-index).

- **Accuracy:** Measures the overall proportion of correct predictions.
- **Precision:** Measures the proportion of predicted deaths that are actually deaths.
- **Recall (Sensitivity):** Measures the proportion of actual deaths correctly identified by the model.
- **Specificity:** Measures the proportion of actual survivors correctly identified by the model.
- **F1-Score:** Provides a balance between Precision and Recall.

The Confusion Matrix consists of four components:

| | Predicted Not Died | Predicted Died |
|---|---|---|
| Actual Not Died | True Negative (TN) | False Positive (FP) |
| Actual Died | False Negative (FN) | True Positive (TP) |

## Tools & Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Statistical Analysis
- Machine Learning
- Survival Analysis
