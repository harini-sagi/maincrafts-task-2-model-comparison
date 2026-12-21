# House Price Prediction Using Regression Models

**Maincrafts Technology – Internship Task 2**

## Project Overview
This project compares Linear Regression, Ridge Regression, and Decision Tree Regression to predict median house values using the California Housing Dataset. It includes feature scaling, cross-validation, and tuning the Decision Tree depth.

## Objectives
- Load and understand the California Housing Dataset.
- Prepare and scale the input features.
- Train and compare three regression models.
- Tune the Decision Tree depth using cross-validation.
- Evaluate models using RMSE and R².
- Visualize predictions and select the best model.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Dataset
California Housing Dataset provided through Scikit-learn. The target is median house value, measured in units of $100,000.

## Model Performance

| Model | CV RMSE | Test RMSE | Test R² |
|---|---:|---:|---:|
| Linear Regression | 0.7205 | 0.7456 | 0.5758 |
| Ridge Regression | 0.7205 | 0.7456 | 0.5758 |
| Decision Tree (depth 5) | 0.7127 | 0.7242 | 0.5997 |
| Tuned Decision Tree (depth 8) | 0.6368 | 0.6497 | 0.6779 |

The tuned Decision Tree had the lowest cross-validation RMSE among the compared configurations. It explained approximately 67.79% of the variation in median house values on the test dataset.

## Project Files
- `AI_ML_Task2_Model_Comparison.ipynb` – Complete implementation, model comparison, and visualizations.
- `Maincrafts_Task2_House_Price_Model_Comparison_Report.pdf` – Project report.

## Internship
Completed as part of the Maincrafts Technology Internship Program.
