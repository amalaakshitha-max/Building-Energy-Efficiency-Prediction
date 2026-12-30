# Building-Energy-Efficiency-Prediction
Machine Learning project to predict building heating and cooling loads using Linear Regression and Random Forest Regression.

## 1. Project Overview
This project uses Machine Learning techniques to predict the heating load and cooling load of buildings based on their physical characteristics.

## 2. Problem Statement
To develop a Machine Learning model that predicts building heating and cooling loads and identifies the important features influencing energy efficiency.

## 3. Dataset

- **Dataset name:** Energy Efficiency
- **Source:** UCI Machine Learning Repository
- **Dataset file:** `ENB2012_data.xlsx`
- **File format:** Excel (`.xlsx`)
- **Number of observations:** 768
- **Input features:** 8
- **Target variables:** 2
- **Dataset link:** [UCI Energy Efficiency Dataset](https://archive.ics.uci.edu/dataset/242/energy+efficiency)

The dataset was created by **Athanasios Tsanas and Angeliki Xifara (2012)** and downloaded from the UCI Machine Learning Repository. It was used for model training and evaluation.

**Citation:** https://doi.org/10.24432/C51307

## 4. Input Features
- X1 – Relative Compactness
- X2 – Surface Area
- X3 – Wall Area
- X4 – Roof Area
- X5 – Overall Height
- X6 – Orientation
- X7 – Glazing Area
- X8 – Glazing Area Distribution

## 5. Target Variables
- Y1 – Heating Load
- Y2 – Cooling Load

## 6. Machine Learning Algorithms
1. Linear Regression
2. Random Forest Regression

## 7. Model Evaluation
The models were evaluated using:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

Random Forest Regression achieved better test-set performance than Linear Regression for both target variables.

## 8. Feature Importance
Random Forest feature importance analysis identified Relative Compactness (X1) and Overall Height (X5) as the most influential features in the trained model.

## 9. Conclusion
The Random Forest Regression model performed better than Linear Regression in predicting heating and cooling loads based on the test-set evaluation results. The trained model was saved and successfully used to predict loads for a new building configuration.
