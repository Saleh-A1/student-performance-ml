# Student Performance Prediction (Machine Learning)

Predicting students' final grade (G3, scale 0-20) using Linear Regression and Random Forest.

## Project Files
- `Student_Performance_ML.ipynb`: Google Colab notebook with the full code
- `student-mat.csv`: dataset
- `Student_Performance_Presentation.pptx`: project presentation

## Dataset
Student Performance (Math course) from the UCI Machine Learning Repository (Cortez & Silva, 2008): 395 students and 32 features such as study time, failures, absences and family background.

## Method
1. One-Hot Encoding for categorical columns and scaling for numeric columns
2. Train/test split (80% / 20%)
3. Models: Linear Regression (baseline) and Random Forest
4. Evaluation using MAE, RMSE and R²

## Results (test set)
| Experiment | Model | MAE | R² |
|---|---|---|---|
| A: with G1, G2 | Linear Regression | 1.65 | 0.72 |
| A: with G1, G2 | Random Forest | 1.19 | 0.80 |
| B: without G1, G2 | Linear Regression | 3.40 | 0.14 |
| B: without G1, G2 | Random Forest | 2.97 | 0.31 |

Previous grades (especially G2) are the strongest predictors. Without them, absences and past failures matter most.

## How to Run
1. Open the notebook in Google Colab
2. Upload `student-mat.csv` to the Colab files panel
3. Runtime → Run all

## Authors
Saleh Abdulwarith
