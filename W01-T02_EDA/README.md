# Week 01 - Task 02: Exploratory Data Analysis (EDA)

## Project Overview
This project performs Exploratory Data Analysis (EDA) on the Titanic dataset using Python, Pandas, Seaborn, and Matplotlib.

The purpose is to explore passenger information, visualize data distributions, identify patterns, and understand the factors associated with passenger survival.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- Seaborn
- Matplotlib
- GitHub

## Dataset
The Titanic dataset was loaded using Seaborn's built-in dataset.

- Total rows: 891
- Total columns: 15
- Target variable: `survived`

## Tasks Performed

1. Explored the dataset and inspected its structure.
2. Created an age distribution histogram.
3. Created a fare distribution histogram.
4. Visualized survival rates by passenger class.
5. Visualized survival rates by gender.
6. Created a box plot of ticket fares by passenger class.
7. Created a correlation heatmap.
8. Calculated survival rates by gender, passenger class, and embarkation town.
9. Identified five important insights.
10. Selected three potentially useful features for survival prediction.

## Key Findings

- Female passengers had a survival rate of 74.20%.
- Male passengers had a survival rate of 18.89%.
- First-class passengers had a survival rate of 62.96%.
- Second-class passengers had a survival rate of 47.28%.
- Third-class passengers had a survival rate of 24.24%.
- Passengers who embarked at Cherbourg had the highest survival rate among the three embarkation towns.

## Selected Features

The following three columns were selected as potentially useful features for predicting survival:

1. `sex`
2. `pclass`
3. `fare`

Target variable: `survived`

## Conclusion

This EDA project helped identify patterns, examine missing values, understand distributions, and explore relationships between passenger characteristics and survival.

The findings can be used as a foundation for future machine learning classification models.
