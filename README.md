# Car Price Prediction with Machine Learning

Task 3 for the Data Science Internship at AI Tech Gen Technologies.

## Overview
A regression workflow to predict used car resale prices based on ex-showroom price, vehicle age, kilometers driven, fuel type, seller type, and transmission.

## Workflow
- **Feature Engineering:** Converted manufacturing year into `Car_Age` and one-hot encoded categorical variables (`Fuel_Type`, `Seller_Type`, `Transmission`).
- **Modeling:** Trained and compared Linear Regression and Random Forest Regressor on an 80/20 split.
- **Evaluation:** Evaluated both models using $R^2$, MAE, and RMSE, and visualized actual vs. predicted prices alongside feature importance.

## Key Takeaway
Ex-showroom price (`Present_Price`) and `Car_Age` are the strongest drivers of resale value, with Random Forest capturing non-linear depreciation much better than Linear Regression.

## Tech Stack
- Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
