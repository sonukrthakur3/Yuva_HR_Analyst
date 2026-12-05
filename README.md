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
