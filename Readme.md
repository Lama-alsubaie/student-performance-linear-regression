[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/uG3w_74A)
# Linear Regression Project – Student Performance

## Objective
Build a Linear Regression model to predict student performance.

Follow the correct Data Science workflow.

---

## Required Project Structure

linear-regression-project/

│  
├── Student_Performance.csv  
├── 01_EDA.ipynb  
├── 02_Data_Cleaning.ipynb  
├── 03_Modeling_and_Evaluation.ipynb  
└── README.md  

---

## Project Requirements

- Perform EDA  
- Clean and prepare the data  
- Train a Linear Regression model  
- Evaluate the model  
- Interpret your results  

Use proper Markdown explanations inside notebooks.

---

## Required Libraries

pip install pandas numpy matplotlib seaborn scikit-learn


---

# 📊 Project Implementation Summary

## Overview
This project successfully applies Linear Regression to predict student performance using academic and behavioral features.

## Models Developed

### Model 1 – Full Feature Model
- R² ≈ 0.988
- MSE ≈ 4.24

### Model 2 – Without Previous Scores
- R² ≈ 0.11
- MSE ≈ 322

## Key Insights
- Previous Scores is the dominant predictive feature.
- Hours Studied also contributes positively.
- Removing key features significantly reduces performance.
- Residual analysis confirms that linear regression assumptions are satisfied for the full model.

## Conclusion
The project demonstrates the importance of feature selection, model evaluation, and proper interpretation of regression results.