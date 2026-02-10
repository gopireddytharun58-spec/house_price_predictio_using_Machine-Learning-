# House Price Prediction

## Overview
This project predicts house prices using machine learning regression models. The dataset includes property details such as area, bedrooms, bathrooms, age, location, and property type. The goal is to build, evaluate, and improve models that estimate property prices accurately.

#### 📂 Project Workflow

#### Day 1: Understand the Data
- Load dataset (house_prices.csv)
- Check for missing values
- Visualize relationships (Price vs Area, Location, Property Type)
#### Day 2: Data Preparation
- Drop Property_ID (identifier)
- Encode categorical variables (Location, Property_Type)
- Train‑test split (80/20)
#### Day 3: Build First Model (From Scratch)
- Implement Linear Regression using the Normal Equation
- Compute coefficients manually with NumPy
- Compare predictions vs actual values
#### Day 4: Train with scikit‑learn
- Fit LinearRegression model
- Make predictions on test data
- Extract coefficients
#### Day 5: Evaluate Model
- Metrics: MAE, MSE, R²
- Visualize predictions vs actual prices
#### Day 6: Improve Model
- Add polynomial features
- Train Decision Tree & Random Forest regressors
- Compare performance
#### Day 7: Interpret & Present
- Analyze coefficients (Linear Regression)
- Extract feature importances (Random Forest)
- Present insights

#### 🛠️ Tech Stack
- Languages: Python
- Libraries: pandas, NumPy, scikit‑learn, seaborn, matplotlib
- Models: Linear Regression, Polynomial Regression, Decision Tree, Random Forest

#### 📊 Results & Insights
- City Center properties are the most expensive.
- Area and Property Type are strong predictors of price.
- Random Forest outperformed Linear Regression in accuracy.
