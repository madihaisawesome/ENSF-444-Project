# ENSF-444 Project

## Overview
This project predicts the percentage of children experiencing difficulty finding child care in Canadian regions using Statistics Canada data.

The problem was framed for the Canadian Family Support Agency (CFSA), which could use the predictions to better understand where child care access is most difficult and where support may be needed.

## Dataset
- Source: Statistics Canada, Table 42-10-0110-01
- File used in this repository: [Dataset.csv](Dataset.csv)
- Target variable: VALUE
- Prediction goal: estimate the child care difficulty percentage from the available regional and demographic indicators

## Project Requirements
The project proposal calls for a regression solution and includes the following model types:
- Ridge Regression as a baseline model
- K-Nearest Neighbors Regressor as a non-linear model
- Decision Tree Regressor as a non-linear model

## Current Repository Contents
- [KNN.ipynb](KNN.ipynb) - notebook for the KNN approach
- [DecisionTreeRegressor.ipynb](DecisionTreeRegressor.ipynb) - notebook for the decision tree approach
- [FinalCode.ipynb](FinalCode.ipynb) - consolidated notebook version of the project workflow
- [Dataset.csv](Dataset.csv) - source data used by the notebooks

## Preprocessing Steps
The notebooks apply the following preprocessing steps:
- load the CSV dataset locally
- drop rows with missing target values
- remove columns that are entirely missing
- split the data into features and target
- treat numeric and categorical features separately
- impute missing numeric values with the median
- impute missing categorical values with the most frequent value
- one-hot encode categorical variables
- split the data into training and test sets

## Decision Tree Workflow
The decision tree notebook uses:
- `ColumnTransformer` for preprocessing
- `Pipeline` to combine preprocessing and modeling
- `DecisionTreeRegressor` for training
- evaluation with MAE, RMSE, and R²

It also displays:
- the most important features
- sample actual vs. predicted values

## Notes on the Notebooks
Earlier notebook versions stored failed outputs inside the `.ipynb` file. The current version has been cleaned and re-run so the notebook reflects the working code instead of stale error messages.

## Requirements
Recommended Python packages:
- numpy
- pandas
- scikit-learn

## How to Run
1. Open the repository in VS Code or Jupyter.
2. Make sure `Dataset.csv` is in the project root.
3. Open one of the notebooks.
4. Run the cells from top to bottom.

## Expected Output
When the decision tree notebook runs successfully, it prints:
- dataset shape
- train/test split sizes
- MAE, RMSE, and R²
- top feature importances
- sample predictions

## Future Improvements
- add the Ridge Regression baseline notebook or section if your instructor expects the full comparison in the repository
- tune hyperparameters for KNN and Decision Tree
- compare model performance in a single summary table