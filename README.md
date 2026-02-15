# Assignment06_Linear-Regression

Regression

Regression Assignment Objective:
The objective of this assignment is to evaluate your understanding of regression techniques in
supervised learning by applying them to a real-world dataset.
Dataset:
Use the California Housing dataset available in the sklearn library. This dataset contains
information about various features of houses in California and their respective median prices.
Key Components to be Fulfilled:
1. Loading and Preprocessing (2 marks):
● Load the California Housing dataset using the fetch_california_housing function
from sklearn.
● Convert the dataset into a pandas DataFrame for easier handling. Handle
missing values (if any) and perform necessary feature scaling (e.g.,
standardization).
● Explain the preprocessing steps you performed and justify why they are
necessary for this dataset.

2. Regression Algorithm Implementation (5 marks):
● Implement the following regression algorithms:
○ Linear Regression
○ Decision Tree Regressor
○ Random Forest Regressor
○ Gradient Boosting Regressor
○ Support Vector Regressor (SVR)
● For each algorithm: Provide a brief explanation of how it works. Explain why it
might be suitable for this dataset.
3. Model Evaluation and Comparison (2 marks):
● Evaluate the performance of each algorithm using the following metrics:
○ Mean Squared Error (MSE)
○ Mean Absolute Error (MAE)
○ R-squared Score (R2)
● Compare the results of all models and identify: The best-performing algorithm
with justification and the worst-performing algorithm with reasoning.

4. Timely Submission (1 mark):
● Submit your code in a Jupyter Notebook format via a GitHub link.
● Ensure that your code is well-documented and explanations are clear and
concise.
● Submission Guidelines: Use Python and Jupyter Notebook for implementation.
Submit the GitHub repository link containing the code and all necessary files.

###############################################################
# Regression Analysis on California Housing Dataset

## Project Overview

This project applies multiple regression algorithms to the California Housing dataset to predict median house prices. The objective is to understand how different machine learning regression models perform on a real-world dataset and compare their accuracy.

## Dataset Description

The dataset contains information about housing features such as income, house age, number of rooms, population, and geographic location. The target variable represents the median house value.

## Preprocessing Steps

* Converted the dataset into a Pandas DataFrame for easier handling
* Checked for missing values (none were found)
* Applied feature scaling using standardization
* Split the dataset into training and testing sets

## Regression Models Implemented

The following regression algorithms were implemented and compared:

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor
* Gradient Boosting Regressor
* Support Vector Regressor (SVR)

Each model was trained on the training dataset and evaluated using the R² score and Mean Squared Error.

##  Model Evaluation

Model performance was compared using evaluation metrics. Ensemble models such as Random Forest and Gradient Boosting generally produced higher accuracy, showing their ability to capture complex relationships in the dataset.

##  Key Insights

* Median income is a strong predictor of house prices
* Advanced ensemble models outperform simpler models
* Feature scaling improves model performance
* The dataset contains no missing values and is clean for analysis

##  Conclusion

This project demonstrates how different regression techniques can be applied to predict housing prices. Ensemble learning methods provide better performance, but simpler models like Linear Regression serve as useful baselines for comparison.

##  Tools and Libraries Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn



**Author:** Athira Sivadas

Ensure proper documentation, including code comments and markdown
explanations.
