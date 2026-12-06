# Week 1: Data Collection & Preparation — HR Data Analyst Internship

## Overview
This repository contains the data cleaning pipeline, raw and cleaned HR datasets, and documentation for **Week 1: Data Collection & Preparation** of the HR Data Analyst Internship. The goal is to audit raw HR data, resolve data quality and formatting issues, derive key tenure/age metrics, and validate the cleaned dataset for downstream analysis.

## Repository Structure
- `week1.ipynb` — Google Colab notebook containing the step-by-step data cleaning, feature engineering, validation, and export code.
- `Messy_HR_Dataset_Detailed.csv` — Raw HR dataset (`3,150` rows, `39` columns).
- `Cleaned_HR_Dataset_Detailed.csv` — Cleaned and validated HR dataset (`3,000` rows, `40` columns).

## Data Quality Issues Identified (Raw Audit)
- **Duplicates:** `150` duplicate rows found across `3,150` records (`3,000` unique `Employee ID`s).
- **Whitespace & Casing:** Leading/trailing/extra spaces in text fields (including `DepartmentType` and `Title`) and mixed email casing.
- **Categorical & Missing Values:** `'Unk'` label in `TerminationType`, and missing values in `ExitDate` and `TerminationDescription` (largely corresponding to active/non-terminated employees).
- **Date Consistency:** Multiple date columns (`StartDate`, `ExitDate`, `DOB`, `Survey Date`, `Training Date`) requiring standardized parsing.

## Cleaning & Validation Steps
1. **Deduplication:** Removed `Unnamed: 0` (if present), exact duplicate rows, and duplicate `Employee ID` records, retaining `3,000` unique employee records.
2. **Text & Category Standardization:** Stripped extra whitespace across string columns, standardized `TerminationType` (`Unk` -> `Unknown`), and lowercased `ADEmail`.
3. **Missing Value Handling:** Labeled `TerminationDescription` clearly (`Not Applicable (Active / Non-Terminated)` for active employees and `Not Provided` otherwise), while retaining `NaT`/`NaN` for `ExitDate` where no exit occurred.
4. **Date Parsing & Feature Engineering:** Parsed date columns into standard datetime format and added `Age_Years` and `Tenure_Years`.
5. **Validation Checks:** Verified unique `Employee ID`s, non-negative `Training Cost`, and valid `Current Employee Rating` (`1`–`5`).

## Cleaned Dataset Summary
- **Records:** `3,000` employees across `40` columns
- **Age (`Age_Years`):** Mean `55.24` (Min `25.4`, Median `54.9`, Max `85.3`)
- **Tenure (`Tenure_Years`):** Mean `3.52` years (Min `0.00`, Median `3.50`, Max `8.33`)
- **Training Duration (Days):** Mean `2.98` (Min `1`, Max `5`)
- **Training Cost:** Mean `558.63` (Min `100.04`, Median `572.13`, Max `999.97`)

## How to Run (Google Colab / Python)
1. Open `week1.ipynb` in **Google Colab** (or run it locally in Jupyter/Python).
2. Upload `Messy_HR_Dataset_Detailed.csv` when prompted or keep it in the working directory.
3. Run all cells sequentially (`Runtime -> Run all`) to generate `Cleaned_HR_Dataset_Detailed.csv` and print validation summaries.

##

# Week 2: Statistical Analysis & Trend Identification — HR Data Analyst Internship

## Overview
This folder contains the statistical exploration, hypothesis testing, visualizations, and summary workbook for **Week 2: Statistical Analysis & Trend Identification** of the HR Data Analyst Internship. Using the cleaned HR dataset (`3,000` employee records across `40` columns), this analysis evaluates central tendency, variability, department-level patterns, correlations with employee ratings, and statistical hypothesis tests.

## Folder Structure (`Week2/`)
- `week2.ipynb` — Google Colab notebook containing descriptive statistics, department aggregations, correlation analysis, hypothesis tests, and chart generation.
- `Week2_HR_Statistical_Analysis.xlsx` — Excel workbook containing statistical summary tables and cross-tabulations (if placed inside `Week2/`).
- `chart1_training_cost_dist.png` — Histogram with KDE showing training cost distribution.
- `chart2_tenure_by_department.png` — Box plot comparing employee tenure across departments.
- `chart3_rating_engagement_dept.png` — Grouped bar chart comparing average rating and engagement score by department.
- `chart4_rating_correlations.png` — Horizontal bar chart showing Pearson correlation coefficients with `Current Employee Rating`.

## Descriptive Statistics Highlights (n = 3,000)
- **Age (`Age_Years`):** Mean `55.24`, Median `54.90`, Std Dev `17.69`, IQR `31.30`, Range `25.40` – `85.30`, Skewness `0.002`
- **Tenure (`Tenure_Years`):** Mean `3.52`, Median `3.50`, Std Dev `2.58`, IQR `4.68`, Range `0.00` – `8.33`, Skewness `0.238`
- **Current Employee Rating:** Mean `2.97`, Median `3.00`, Std Dev `1.02`, IQR `1.00`, Range `1.00` – `5.00`, Skewness `0.060`
- **Engagement Score:** Mean `2.94`, Median `3.00`, Std Dev `1.43`, IQR `2.00`, Range `1.00` – `5.00`, Skewness `0.054`
- **Satisfaction Score:** Mean `3.02`, Median `3.00`, Std Dev `1.41`, IQR `2.00`, Range `1.00` – `5.00`, Skewness `-0.038`
- **Work-Life Balance Score:** Mean `2.99`, Median `3.00`, Std Dev `1.41`, IQR `2.00`, Range `1.00` – `5.00`, Skewness `0.009`
- **Training Duration (Days):** Mean `2.98`, Median `3.00`, Std Dev `1.42`, IQR `2.00`, Range `1.00` – `5.00`, Skewness `0.026`
- **Training Cost:** Mean `558.63`, Median `572.13`, Std Dev `263.22`, IQR `459.40`, Range `100.04` – `999.97`, Skewness `-0.070`

## Key Analytical & Inferential Findings
- **Department Trends:** Headcount is concentrated in **Production** (`2,020`), **IT/IS** (`430`), and **Sales** (`331`), while **Executive Office** (`24`) shows a lower median tenure (`~1.85` years) and a few upper tenure outliers.
- **Correlation with Performance Rating:** Linear (Pearson `r`) and rank (Spearman `ρ`) correlations between `Current Employee Rating` and metrics such as `Work-Life Balance Score` (`r = 0.0324`, `p = 0.0761`), `Engagement Score` (`r = 0.0214`, `p = 0.2413`), `Satisfaction Score` (`r = -0.0291`, `p = 0.1106`), `Tenure_Years` (`r = -0.0100`, `p = 0.5836`), and `Training Cost` (`r = 0.0091`, `p = 0.6194`) are weak and statistically non-significant at $\alpha = 0.05$.
- **Hypothesis Testing ($\alpha = 0.05$):**
  - **One-Way ANOVA (`Current Employee Rating` by `DepartmentType`):** `F = 0.5847`, `p = 0.7118` (no statistically significant difference across departments).
  - **Chi-Square Test (`Training Outcome` vs `Performance Score`):** `χ² = 7.9356`, `df = 9`, `p = 0.5406` (no significant association observed).
  - **Mann-Whitney U Test (`Engagement Score`: Active vs Non-Active):** `U = 678590.0`, `p = 0.4855` (no statistically significant difference between groups).

## How to Run (Google Colab / Python)
1. Open `Week2/week2.ipynb` in **Google Colab** (or Jupyter/Python).
2. Ensure `Cleaned_HR_Dataset_Detailed.csv` is available in the working environment.
3. Run all cells (`Runtime -> Run all`) to reproduce the statistics, generate `Week2_HR_Statistical_Analysis.xlsx`, and export `chart1_training_cost_dist.png` through `chart4_rating_correlations.png`.
   


##
# Week 3: Data Visualization & Reporting — HR Data Analyst Internship

## Overview
This folder contains the executive HR visualization dashboard and storytelling code for **Week 3: Data Visualization & Reporting** of the HR Data Analyst Internship. Using the cleaned workforce dataset (`3,000` employees across `40` columns), this deliverable translates statistical findings into a clean, executive-ready dashboard tailored for both technical and non-technical HR stakeholders.

## Dashboard Preview
![HR Analytics Executive Dashboard](Week3/Week3_HR_Executive_Dashboard.png)

## Folder Structure (`Week3/`)
- `week3.ipynb` — Google Colab notebook generating the 5-panel HR Analytics Executive Dashboard and exporting the high-resolution dashboard image.
- `Week3_HR_Executive_Dashboard.png` — Static executive dashboard showcasing key HR KPIs, headcount composition, performance tiers, department experience scores, training outcomes, and tenure distribution.

## Dashboard Components & Design Rationale
1. **Executive KPI Banner:** Highlights top-level workforce health metrics at a glance (`3,000` Total Employees, `81.9%` Active Rate, `2.97/5.0` Average Rating, `2.94/5.0` Average Engagement, `3.52` Years Average Tenure, and `$558.63` Average Training Cost).
2. **Workforce Headcount by Department (Stacked Horizontal Bar Chart):** Compares active vs. inactive/exited employees across departments, highlighting workforce concentration in **Production** (`2,020`), **IT/IS** (`430`), and **Sales** (`331`).
3. **Performance Rating Tier Distribution (Annotated Bar Chart):** Shows both employee counts and percentage shares across performance tiers (`78.7%` **Fully Meets**, `12.3%` **Exceeds**, `5.9%` **Needs Improvement**, and `3.1%` **PIP**) so HR can quickly size coaching and recognition needs.
4. **Mean Experience Scores by Department (Heatmap):** Uses color intensity and direct numeric annotations across Rating, Engagement, Satisfaction, and Work-Life Balance (`1–5` scale) to reveal outliers—specifically lower satisfaction in **Admin Offices** (`2.51`).
5. **Training Program Outcomes Across Workforce (Grouped Bar Chart):** Tracks `Completed`, `Passed`, `Incomplete`, and `Failed` counts across five core training programs, highlighting higher incomplete/failure volume in **Technical Skills** and **Project Management**.
6. **Tenure (Years) by Employee Status (Box Plot):** Compares tenure distributions across employee statuses, showing that **Active** employees have a substantially higher median tenure (`~4.1` years) than exited/non-active groups (`~1.0`–`1.2` years).

## Actionable HR Recommendations
- **Early-Tenure Retention Focus:** Since non-active and exited employees show much shorter median tenure than active staff, strengthen onboarding, manager check-ins, and role clarity during the first 12–18 months.
- **Targeted Department Pulse Check:** Conduct focused feedback sessions in **Admin Offices** (`2.51` average satisfaction) to address localized workflow or support bottlenecks.
- **Training Delivery Support:** Review curriculum pacing and hands-on mentoring for **Technical Skills** and **Project Management** programs where `Incomplete` and `Failed` outcomes are elevated.
- **Structured Coaching for Bottom 9%:** Pair the `270` employees in **Needs Improvement** (`177`) and **PIP** (`93`) tiers with milestone-based coaching plans.

## How to Run (Google Colab / Python)
1. Open `Week3/week3.ipynb` in **Google Colab** (or Jupyter/Python).
2. Ensure `Cleaned_HR_Dataset_Detailed.csv` is available in the working directory.
3. Run all cells (`Runtime -> Run all`) to generate and download `Week3_HR_Executive_Dashboard.png`.


##
# Employee Turnover & Non-Active Prediction (HR Analytics)

An end-to-end machine learning pipeline built in Python (`scikit-learn`) to predict employee non-active / turnover status (`Is_Non_Active`) using demographic, tenure, engagement, satisfaction, work-life balance, performance, and training features.

---

## Project Overview

- **Target Variable:** `Is_Non_Active` (`1` = Non-Active / Exited / Inactive where `EmployeeStatus != "Active"`, `0` = Active)
- **Input Dataset:** `Cleaned_HR_Dataset_Detailed.csv`
- **Train / Test Split:** Stratified 80/20 split (`random_state=42`, test set `n = 600`)
- **Validation Strategy:** 5-Fold Stratified Cross-Validation (`StratifiedKFold`, scoring by `ROC-AUC`)
- **Saved Model Artifact:** `week4_hr_turnover_model.joblib` (Gradient Boosting pipeline with preprocessing)

---

## Features Used

### Numerical Features (`StandardScaler`)
- `Age_Years`
- `Tenure_Years`
- `Current Employee Rating`
- `Engagement Score`
- `Satisfaction Score`
- `Work-Life Balance Score`
- `Training Duration(Days)`
- `Training Cost`

### Categorical Features (`OneHotEncoder(handle_unknown="ignore")`)
- `DepartmentType`
- `EmployeeType`
- `PayZone`
- `EmployeeClassificationType`
- `GenderCode`
- `Performance Score`
- `Training Type`
- `Training Outcome`

---

## Models & Evaluation Results

Three classification pipelines were benchmarked using a shared `ColumnTransformer` preprocessing step:

| Model | 5-Fold CV ROC-AUC | Test Accuracy | Test ROC-AUC | Precision (Class 1) | Recall (Class 1) | F1-Score (Class 1) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** | `0.8137 (+/- 0.0088)` | `0.8183` | `0.8112` | `0.4865` | `0.1667` | `0.2483` |
| **Random Forest** | `0.8235 (+/- 0.0221)` | `0.8200` | `0.8181` | `0.0000` | `0.0000` | `0.0000` |
| **Gradient Boosting** *(Selected)* | **`0.8275 (+/- 0.0248)`** | **`0.8350`** | **`0.8272`** | **`0.6667`** | **`0.1667`** | **`0.2667`** |

### Confusion Matrix — Gradient Boosting (Test Set, `n = 600`)

| | Predicted: Active (`0`) | Predicted: Non-Active (`1`) |
| :--- | :---: | :---: |
| **Actual: Active (`0`)** | `483` | `9` |
| **Actual: Non-Active (`1`)** | `90` | `18` |

### Classification Report Summary
- **Active (`0`)** (`support = 492`): Precision `0.84`, Recall `0.98`, F1-Score `0.91`
- **Non-Active (`1`)** (`support = 108`): Precision `0.67`, Recall `0.17`, F1-Score `0.27`
- **Overall Accuracy:** `0.83` (`macro avg` F1: `0.59`, `weighted avg` F1: `0.79`)

> **Key Takeaway:** Gradient Boosting achieved the strongest ranking and discrimination performance (`0.8275` CV ROC-AUC and `0.8272` Test ROC-AUC) and highest precision (`0.67`) on non-active employees. However, because `Non-Active (1)` is the minority class (`108` out of `600` test records) and default `0.5` probability thresholding favors high specificity (`0.98` recall on Active), tuning the classification threshold or applying class-imbalance techniques can improve minority-class recall in future iterations.

---

## Repository Structure

```text
├── Cleaned_HR_Dataset_Detailed.csv   # Cleaned HR dataset
├── week4_hr_turnover_model.joblib    # Serialized Gradient Boosting pipeline
├── week4_model_evaluation.png        # ROC curves & Confusion Matrix visualization
├── week4_feature_importance.png      # Top 10 most important features chart
└── README.md                         # Project documentation

---

##
### Install Dependencies
Bash
pip install pandas numpy scikit-learn matplotlib seaborn joblib

### Load Saved Pipeline for Inference
Python
import joblib
import pandas as pd

model = joblib.load("week4_hr_turnover_model.joblib")

# Example: pass a DataFrame `new_employees` containing the required feature columns
predictions = model.predict(new_employees)
probabilities = model.predict_proba(new_employees)[:, 1]
