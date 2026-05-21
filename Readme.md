# House Price Prediction using Linear Regression

## Overview

This project implements a Linear Regression model to predict house prices based on:

* Square Footage
* Number of Bedrooms
* Number of Bathrooms

The model is trained using the Kaggle House Prices dataset.

---

# Dataset

Dataset used:
House Prices - Advanced Regression Techniques

Features used in this project:

* `GrLivArea` → Above ground living area (square footage)
* `BedroomAbvGr` → Number of bedrooms
* `FullBath` → Number of bathrooms

Target variable:

* `SalePrice` → House price

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

---

# Steps Performed

1. Imported required libraries
2. Loaded the dataset
3. Selected important features
4. Split dataset into training and testing sets
5. Trained Linear Regression model
6. Predicted house prices
7. Evaluated model performance using:

   * Mean Absolute Error (MAE)
   * R² Score
8. Visualized results using plots

---

# Model Used

Linear Regression

The regression equation is:

y = b_0 + b_1x_1 + b_2x_2 + b_3x_3

Where:

* (y) = Predicted House Price
* (x_1) = Square Footage
* (x_2) = Bedrooms
* (x_3) = Bathrooms

---

# Results

The model predicts house prices with reasonable accuracy using selected features.

Evaluation metrics used:

* Mean Absolute Error (MAE)
* R² Score

---

# Data Visualization

Plots included:

* Actual vs Predicted Prices
* Square Footage vs Sale Price
* Regression Line Plot

---

# Conclusion

This project demonstrates how Linear Regression can be used for house price prediction using basic housing features. The model can be further improved by using additional features and advanced machine learning algorithms.

---

# Future Improvements

* Feature Engineering
* Handling Missing Values
* Feature Scaling
* Random Forest Regressor
* XGBoost Regressor

---

# Author

Jayanth4551
