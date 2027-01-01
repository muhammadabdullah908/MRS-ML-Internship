# W03-T01: Linear Regression – Predicting House Prices

## Project Overview
This project focuses on understanding and implementing Linear Regression using the California Housing dataset. The objective was to predict median house values based on housing and geographical features and evaluate model performance using MAE, RMSE, and R².

## Dataset
- **Dataset:** California Housing Dataset
- **Source:** Scikit-learn
- **Total Records:** 20,640
- **Input Features:** 8
- **Target Variable:** `MedHouseVal`
- **Missing Values:** 0

## Features Used
1. `MedInc` – Median household income.
2. `HouseAge` – Median house age.
3. `AveRooms` – Average number of rooms.
4. `AveBedrms` – Average number of bedrooms.
5. `Population` – Population of the area.
6. `AveOccup` – Average household occupancy.
7. `Latitude` – Geographical latitude.
8. `Longitude` – Geographical longitude.

## Exploratory Data Analysis (EDA)
- Created a histogram to examine the distribution of median house values.
- Created a scatter plot to explore the relationship between median income and house values.
- Observed a positive relationship between median income and median house value.
- Most house values were concentrated in the lower-to-middle range, with a spike at the upper dataset limit of 5.0.

## Model Development
- **Algorithm:** Linear Regression
- **Train-Test Split:** 80% training and 20% testing
- **Random State:** 42
- **Training Records:** 16,512
- **Testing Records:** 4,128

## Model Evaluation

The Linear Regression model was evaluated against a baseline model that always predicts the mean training target value.

| Metric | Linear Regression | Baseline |
|---|---:|---:|
| MAE | 0.5332 | 0.9061 |
| RMSE | 0.7456 | 1.1449 |
| R² Score | 0.5758 | -0.0002 |

## Coefficient Interpretation

| Feature | Coefficient |
|---|---:|
| AveBedrms | 0.783145 |
| MedInc | 0.448675 |
| HouseAge | 0.009724 |
| Population | -0.000002 |
| AveOccup | -0.003526 |
| AveRooms | -0.123323 |
| Latitude | -0.419792 |
| Longitude | -0.433708 |

Positive coefficients indicate a positive relationship with predicted house value, while negative coefficients indicate a negative relationship, holding other features constant.

The model intercept was **-37.0233**.

## Predicted vs Actual Analysis

The predicted vs actual scatter plot compares the model's predictions with actual house values. Points closer to the perfect-prediction reference line indicate more accurate predictions.

- Average absolute error: 0.5332
- Maximum absolute error: 9.8753
- Minimum absolute error: 0.000053

The model captures general patterns in house values but makes some large individual prediction errors.

## Conclusion

The Linear Regression model achieved an R² score of 0.5758 and performed better than the mean-value baseline across all three evaluation metrics. The results show that housing and geographical features contain useful information for predicting house values. However, some large prediction errors indicate that the model does not capture every pattern in the dataset.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Learning Outcomes
- Understood Linear Regression and its working.
- Performed exploratory data analysis.
- Applied an 80/20 train-test split.
- Trained a Linear Regression model.
- Evaluated predictions using MAE, RMSE, and R².
- Compared model performance against a baseline.
- Interpreted model coefficients.
- Visualized actual vs predicted values.
