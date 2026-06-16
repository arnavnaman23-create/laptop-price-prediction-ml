# 💻 Laptop Price Prediction Using Machine Learning

## About the Project

This project focuses on predicting the price of a laptop based on its specifications such as brand, processor, RAM, storage, GPU, display size, operating system, and warranty. The main goal is to understand how different hardware features affect laptop prices and build a machine learning model that can estimate prices accurately.

## Problem Statement

Laptop prices vary depending on their specifications, making it difficult for users to estimate the actual value of a device. This project uses machine learning techniques to analyze laptop features and predict their prices based on historical data.

## Dataset Features

The dataset includes information such as:

* Brand
* Processor
* RAM and RAM Type
* Storage (ROM) and Storage Type
* GPU
* Display Size
* Screen Resolution
* Operating System
* Warranty
* Specification Rating
* Laptop Price

## Tools and Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Joblib

## Machine Learning Models Used

### Linear Regression

Used as a basic regression model to understand the relationship between laptop specifications and price.

### Random Forest Regressor

Used as the final model because it can handle complex relationships between features and generally provides better prediction accuracy.

## Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Encoding
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Model Comparison
9. Saving the Best Model

## Evaluation Metrics

The models were evaluated using:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

## Future Improvements

* Build a web application for real-time price prediction.
* Add a laptop recommendation feature.
* Use advanced models such as XGBoost for better performance.
* Integrate live laptop data from e-commerce platforms.

## Conclusion

This project helped me understand the complete machine learning workflow, including data preprocessing, exploratory data analysis, feature engineering, model training, and evaluation. It also provided practical experience in applying regression algorithms to solve a real-world problem.
