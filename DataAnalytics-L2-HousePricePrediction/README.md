# House Price Prediction using Linear Regression

## Project Overview
This project focuses on predicting house prices using a Linear Regression machine learning model. The model uses property features such as area, number of bedrooms, bathrooms, stories, and other amenities to estimate house prices.

## Objective
- Analyse housing data.
- Perform data cleaning and preprocessing.
- Identify important features affecting house prices.
- Build a Linear Regression model.
- Evaluate model performance using regression metrics.
- Visualise actual and predicted prices.

## Dataset
**Dataset Name:** Housing Dataset

The dataset contains housing information such as:
- Price
- Area
- Bedrooms
- Bathrooms
- Stories
- Main road access
- Guest room availability
- Basement availability
- Hot water heating
- Air conditioning
- Parking
- Preferred area
- Furnishing status

## Tools and Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow
1. Load and inspect the housing dataset.
2. Perform exploratory data analysis.
3. Check and handle missing values.
4. Analyse house price distribution.
5. Select features for prediction.
6. Encode categorical variables using One-Hot Encoding.
7. Generate a correlation heatmap.
8. Split the dataset into 80% training and 20% testing data.
9. Train a Linear Regression model.
10. Predict house prices.
11. Evaluate the model using:
    - Mean Squared Error (MSE)
    - Root Mean Squared Error (RMSE)
    - R² Score
12. Visualise actual versus predicted prices.
13. Analyse residuals.
14. Perform coefficient analysis.
15. Save prediction results to a CSV file.

## Model Evaluation
The Linear Regression model is evaluated using MSE, RMSE, and R² Score. These metrics help measure prediction error and the model's ability to explain variation in house prices.

## Visualisations
- House Price Distribution
- Correlation Heatmap
- Actual vs Predicted House Prices
- Residual Plot
- Feature Coefficient Analysis

## Output Files
- `House_Price_Prediction.ipynb` — Complete notebook with code and analysis.
- `Housing.csv` — Original housing dataset.
- `house_price_predictions.csv` — Actual and predicted house prices.

## Conclusion
This project demonstrates the application of Linear Regression for house price prediction. The model uses property features to estimate prices and evaluates its performance using standard regression metrics. The analysis also highlights the relationship between housing features and their predicted price impact.
