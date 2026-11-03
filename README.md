# Diabetes Prediction Using Machine Learning

A team data mining project exploring the use of NHANES health and laboratory data to classify diabetes status into three categories: normal, prediabetes, and diabetes.

## Project Overview

This project was completed as part of **DATA 240: Data Mining** at **San José State University**.

The objective was to investigate health, demographic, laboratory, dietary, and lifestyle-related variables associated with diabetes status and develop machine learning classification models.

The project used data from the **2013–2014 National Health and Nutrition Examination Survey (NHANES)**. The original data was distributed across multiple files and categories, which were combined and processed to create a dataset for exploratory analysis, feature selection, and classification.

## Problem Statement

Diabetes is influenced by multiple factors, including age, laboratory measurements, health conditions, and lifestyle characteristics.

The project explored whether machine learning techniques could identify relevant features and classify individuals into three diabetes-status categories using the available NHANES data.

The target variable was derived from glycohemoglobin (A1C):

| Class | Category | A1C threshold used in the implementation |
|---|---|---|
| 0 | Normal | Below 5.7% |
| 1 | Prediabetes | 5.7% to 6.4% |
| 2 | Diabetes | 6.5% or higher |

## Dataset

**Source:** National Health and Nutrition Examination Survey (NHANES), 2013–2014.

The project used data from six NHANES categories:

- Demographics
- Dietary data
- Examination data
- Laboratory measurements
- Medications
- Questionnaires

The files were combined using the participant identifier `SEQN`.

The original data contained a large number of variables, mixed data types, and missing values. The team selected relevant features and prepared a consolidated dataset for analysis.

## Project Workflow

### 1. Data Preparation and Cleaning

The team performed data preparation activities that included:

- Combining NHANES datasets using the participant identifier.
- Examining missing-value counts and percentages.
- Removing features with substantial missing data.
- Identifying and removing duplicate columns and records.
- Investigating glycohemoglobin outliers.
- Applying missing-value imputation using statistical measures such as mean and median.
- Renaming selected variables to make them easier to interpret.
- Creating the three-class diabetes target variable.

### 2. Exploratory Data Analysis

Exploratory analysis was used to understand the distributions and relationships among selected variables.

The notebooks include correlation analysis and visualizations such as histograms, boxplots, scatterplots, heatmaps, and violin plots.

### 3. Feature Selection

Multiple feature-selection approaches were explored to identify variables relevant to diabetes classification:

- Correlation-based feature selection
- ANOVA F-test
- Chi-squared feature selection
- Recursive Feature Elimination (RFE)
- Logistic Regression-based feature selection
- Random Forest feature importance
- Extra Trees feature importance
- CatBoost and XGBoost feature importance

Features frequently identified as important included age, glucose, triglycerides, iron, albumin, and other laboratory or health-related measurements.

### 4. Model Development

The shared project notebook includes implementations or modeling sections for:

- Decision Tree Classifier — baseline model
- Random Forest Classifier
- Logistic Regression
- CatBoost Classifier
- Support Vector Machine (SVM)
- Naive Bayes

The notebooks also contain sections exploring hyperparameter tuning for selected models.

## Recorded Model Results

The following results are recorded in the shared final notebook for the test dataset:

| Model | Accuracy | F1 Score |
|---|---:|---:|
| Decision Tree | 78.33% | 0.78 |
| Random Forest | 84.21% | 0.84 |
| Logistic Regression | 84.07% | 0.84 |
| CatBoost | 84.07% | 0.84 |

Random Forest recorded the highest accuracy among these four reported results.

*Note: These are the results recorded in the project notebook. The notebook does not clearly specify the F1 averaging method in the displayed output. SVM and Naive Bayes are included in the modeling code, but comparable final test metrics are not recorded in the inspected notebook.*

## My Contributions — Shwetarani

My individual work focused on laboratory data preparation, statistical analysis, feature exploration, and selected classification-related tasks.

**Laboratory data preparation**

- Worked with the NHANES laboratory dataset.
- Removed participant identifiers and duplicate columns.
- Examined missing-value percentages and removed features with more than 60% missing values in the laboratory-specific analysis.
- Imputed remaining missing values and investigated glycohemoglobin outliers.

**Statistical analysis and exploratory data analysis**
- Performed descriptive statistical analysis to understand variable distributions, central tendencies, variability, and missing-value patterns.
- Conducted correlation analysis to examine relationships between laboratory measurements and glycohemoglobin.
- Applied inferential statistical techniques, including hypothesis testing, to investigate relationships and differences among selected variables.
- Used statistical tests such as ANOVA, chi-square, and t-tests as part of the team's statistical analysis.
- Investigated outliers and assessed their potential impact on the analysis.
- Used statistical findings to support feature exploration and selection.

- Performed statistical analysis of laboratory measurements to understand their distributions and relationships with glycohemoglobin.
- Examined missing-value patterns and assessed the distribution of laboratory variables.
- Investigated outliers in glycohemoglobin measurements.
- Conducted correlation analysis to identify positively and negatively associated laboratory features.
- Used statistical findings to support feature exploration and selection.

**Feature selection and modeling**

- Contributed laboratory feature selection to the consolidated team dataset.
- Worked on Logistic Regression-based feature selection.
- Was assigned SVM and Naive Bayes modeling tasks in the team's shared project plan.

The shared project notes also list ensemble modeling as an assigned task, but the repository does not contain a clearly identifiable completed ensemble implementation; it is therefore not presented as a completed contribution here.

## Tools and Technologies


- **Statistical Analysis:**Statistical analysis: Descriptive statistics, hypothesis testing, ANOVA, chi-square tests, t-tests, correlation analysis, outlier analysis.
- **Programming:** Python
- **Data manipulation:** Pandas, NumPy
- **Statistical analysis:** Descriptive statistics, correlation analysis, missing-value analysis, outlier analysis
- **Data visualization:** Matplotlib, Seaborn
- **Machine learning:** Scikit-learn, CatBoost, XGBoost
- **Development environment:** Google Colab / Jupyter Notebook
- **Dataset:** NHANES 2013–2014

## Team

This was a collaborative four-person project completed for DATA 240 at San José State University.

- Harsimran Kaur
- Saumya Sinha
- Shruthi Sathish
- Shwetarani

## Repository Structure

```text
Data-Mining-Project/
│
├── Cleaned Data/
│
├── Collab Notebooks/
│   ├── Data_Mining_Code_Final_3_28.ipynb
│   ├── Data_Mining_Code_Final_4_24.ipynb
│   ├── Data_Mining_Code_Shruthi_29.ipynb
│   ├── Shwta Rani/
│   ├── Harsimran Kaur/
│   └── Saumya Sinha/
│
├── Merged Data/
│
├── Project Report/
│
└── Raw Data Files/
```

## Limitations and Considerations

- This project was developed as an academic machine learning exercise, not as a clinically validated diagnostic tool.
- The dataset represents NHANES participants from the 2013–2014 survey cycle.
- Missing-value treatment and feature selection decisions can affect model performance.
- The selected predictors include self-reported diabetes diagnosis information. Because the target is derived from A1C, this variable should be reviewed for potential target-related information leakage before interpreting the results as a predictive screening model.
- Further work would benefit from stronger validation, class-specific evaluation metrics, leakage checks, and a reproducible end-to-end pipeline.

## Acknowledgment

This project was completed collaboratively by the DATA 240 team at San José State University. The repository includes individual exploration notebooks and shared notebooks documenting the team's development process.
