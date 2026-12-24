# Week 02 – Task 03: Data Cleaning

## Project Overview
This task focuses on cleaning the Titanic dataset by handling missing values, removing duplicate records, detecting outliers, encoding categorical variables, and preparing a clean dataset for machine learning.

## Dataset Information

- Dataset: Seaborn Titanic Dataset
- Original shape: 891 rows × 15 columns
- Cleaned shape: 775 rows × 9 columns

## Data Cleaning Steps

**1. Missing Values**
- Filled missing `age` values using the median.
- Filled missing `embarked` and `embark_town` values using the mode.
- Dropped `deck` because approximately 77.22% of its values were missing.

**2. Duplicate Removal**
- Identified and removed 116 duplicate rows.
- Verified that no duplicate rows remained.

**3. Outlier Detection**
Used box plots and the IQR method to detect outliers.

- Age outliers detected: 27
- Fare outliers detected: 102
- Retained the identified outliers because extreme values may represent genuine passengers and ticket fares.

**4. Categorical Encoding**
- Encoded `sex`: male = 0, female = 1.
- Applied one-hot encoding to `embarked`.
- Created `embarked_Q` and `embarked_S`.

**5. Feature Selection**
Removed redundant or unnecessary columns:
- `class`
- `who`
- `adult_male`
- `embark_town`
- `alive`
- `alone`

The `alive` column was removed to prevent target leakage.

## Before and After Comparison

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Rows | 891 | 775 |
| Columns | 15 | 9 |
| Missing Values | 869 | 0 |
| Duplicate Rows | See notebook comparison | 0 |

## Final Output

The cleaned dataset was saved as `titanic_clean.csv`.

## Tools and Libraries

- Python
- Pandas
- Seaborn
- Matplotlib
- Google Colab

## Learning Outcomes

Through this task, I learned how to handle missing data, remove duplicates, detect outliers using the IQR method, encode categorical variables, select useful features, and prepare a clean dataset for machine learning.

**Internship:** MRS Machine Learning Internship – Batch 1  
**Instructor:** Muhammad Ramzan
