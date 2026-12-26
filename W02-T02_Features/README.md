# Week 02 – Task 04: Feature Engineering and Your First Baseline Model

## Project Overview
This task focuses on feature engineering, data scaling, and training a baseline machine learning model using the Titanic dataset. The objective was to create useful new features, split the dataset into training and testing sets, apply StandardScaler, and evaluate Logistic Regression performance.

## Dataset Information
- **Dataset:** Titanic Cleaned Dataset
- **Source:** Seaborn Titanic Dataset (cleaned in Week 02 – Task 03)
- **Original cleaned shape:** 775 rows × 9 columns
- **After feature engineering:** 775 rows × 12 columns

## 1. Feature Engineering

Created three new features from existing dataset columns:

| Feature | Calculation | Explanation |
|---|---|---|
| `family_size` | `sibsp + parch + 1` | Calculates the total number of family members travelling together. |
| `is_alone` | `family_size == 1` | Identifies passengers travelling alone (1) or with family (0). |
| `fare_per_person` | `fare / family_size` | Estimates the fare per family member. |

## 2. Train-Test Split

Separated the input features (X) and target variable (y).

- **Target variable:** `survived`
- **Training data:** 80% (620 rows)
- **Testing data:** 20% (155 rows)
- **Random state:** 42

The same random state was used for both models to maintain a consistent comparison.

## 3. Feature Scaling

Applied `StandardScaler` to scale numerical features.

- Fitted the scaler only on training data.
- Transformed training and testing data using the same scaler.
- Avoided data leakage by not fitting the scaler on testing data.

## 4. Model Training

Used **Logistic Regression**, a supervised machine learning classification algorithm, to predict passenger survival.

Two models were trained:

- **Model 1:** Used all 11 features, including the three newly engineered features.
- **Model 2:** Used only the original 8 features without the newly created features.

## 5. Model Performance Comparison

| Model | Number of Features | Test Accuracy |
|---|---:|---:|
| With New Features | 11 | 76.77% |
| Without New Features | 8 | 76.77% |

### Results and Analysis
Both models achieved the same test accuracy of **76.77%**.

The newly engineered features did not improve the accuracy in this experiment, but they also did not reduce the model's performance. This suggests that the original features already provided useful information for this particular Logistic Regression model.

## 6. Tools and Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab

## Learning Outcomes
Through this task, I learned how to:
- Create meaningful features from existing data.
- Separate input features and target variables.
- Split datasets into training and testing sets.
- Apply StandardScaler correctly without data leakage.
- Train a Logistic Regression classification model.
- Evaluate model accuracy and compare different feature sets.

## Final Output
The completed notebook is available in this repository:

`W02-T02_Features.ipynb`

**Internship:** MRS Machine Learning Internship – Batch 1  
**Instructor:** Muhammad Ramzan
