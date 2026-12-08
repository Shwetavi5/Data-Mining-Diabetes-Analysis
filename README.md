# Diabetes Classification from NHANES Health Data

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Google Colab](https://img.shields.io/badge/Colab-F9AB00?logo=googlecolab&logoColor=white)

A team data mining project (DATA 240, San José State University) that integrates six NHANES 2013–2014 health datasets, applies statistical analysis and feature selection, and builds machine learning models to classify participants as **normal**, **prediabetic** or **diabetic**.

## At a glance

| | |
|---|---|
| **Data** | NHANES 2013–2014: demographics, diet, examination, labs, medications, questionnaires |
| **Target** | 3 classes from glycohemoglobin (A1C): Normal < 5.7%, Prediabetes 5.7–6.4%, Diabetes ≥ 6.5% |
| **Best result** | Random Forest, **84.2% accuracy**, F1 0.84 on the test set |
| **Top features** | Age, glucose, triglycerides, iron, albumin and other lab measures |

## Workflow

1. **Data integration:** joined six NHANES files on the participant ID `SEQN` into one dataset.
2. **Data cleaning:** profiled missing values, dropped sparse and duplicate columns, investigated A1C outliers, imputed with mean/median, renamed coded variables to readable names, and built the 3-class target.
3. **Exploratory and statistical analysis:** distributions, correlation heatmaps, boxplots and violin plots; hypothesis testing with ANOVA, chi-square and t-tests.
4. **Feature selection:** correlation, ANOVA F-test, chi-squared, RFE, logistic-regression coefficients, and tree-based importance (Random Forest, Extra Trees, CatBoost, XGBoost).
5. **Modeling:** Decision Tree (baseline), Random Forest, Logistic Regression, CatBoost, SVM and Naive Bayes, with hyperparameter tuning for selected models.

## Results

Test-set results recorded in the final team notebook:

| Model | Accuracy | F1 score |
|---|---:|---:|
| Decision Tree | 78.33% | 0.78 |
| **Random Forest** | **84.21%** | **0.84** |
| Logistic Regression | 84.07% | 0.84 |
| CatBoost | 84.07% | 0.84 |

*SVM and Naive Bayes are implemented in the notebooks, but comparable final test metrics were not recorded. The F1 averaging method is not shown in the notebook output.*

## My contributions (Shwetarani)

- **Laboratory data preparation:** cleaned the NHANES lab dataset, removed identifiers and duplicate columns, dropped features with more than 60% missing values, imputed the rest, and investigated A1C outliers.
- **Statistical analysis:** descriptive statistics, correlation analysis between lab measures and A1C, and hypothesis testing (ANOVA, chi-square, t-tests) to guide feature selection.
- **Feature selection and modeling:** contributed the lab features to the team dataset, worked on logistic-regression-based feature selection, and owned the SVM and Naive Bayes modeling tasks.

## Tech stack

Python · pandas · NumPy · SciPy/statistical testing · Matplotlib · Seaborn · scikit-learn · CatBoost · XGBoost · Google Colab / Jupyter

## Repository structure

```text
Data-Mining-Diabetes-Analysis/
├── Raw Data Files/      # original NHANES CSV/Excel files
├── Merged Data/         # combined and feature-selected datasets
├── Cleaned Data/        # cleaning checkpoints
├── Collab Notebooks/    # final team notebooks + individual member notebooks
└── Project Report/      # pre-report (PDF and DOCX)
```

## Limitations

- An academic exercise, not a clinically validated diagnostic tool.
- Uses a single NHANES survey cycle (2013–2014).
- Imputation and feature-selection choices affect performance.
- Some selected predictors include self-reported diabetes diagnosis; since the target comes from A1C, these should be checked for target leakage before treating the model as a screening tool.
- Next steps: stronger validation, per-class metrics, leakage checks and a reproducible end-to-end pipeline.

## Team

Harsimran Kaur · Saumya Sinha · Shruthi Sathish · Shwetarani
