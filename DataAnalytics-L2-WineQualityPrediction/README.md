# Wine Quality Prediction

## Oasis Infobyte Data Analytics Internship – Level 2 Task 2

### Project Overview
This project focuses on predicting wine quality using machine learning classification algorithms. The red wine dataset contains chemical properties of wine samples and their quality scores.

The quality scores are grouped into three categories:
- **Low Quality:** Score ≤ 5
- **Medium Quality:** Score = 6
- **High Quality:** Score ≥ 7

### Objectives
- Perform Exploratory Data Analysis (EDA).
- Analyze chemical properties and wine quality distributions.
- Identify correlations between chemical features.
- Apply feature engineering to categorize wine quality.
- Train and evaluate multiple classification models.
- Compare model performance.
- Identify important chemical features using Random Forest.

### Dataset
Dataset: Red Wine Quality Dataset

Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/186/wine+quality)

The dataset contains 1,599 wine samples and 11 chemical features.

### Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

### Machine Learning Algorithms
1. Random Forest Classifier
2. SGD Classifier
3. Support Vector Classifier (SVC)

### Project Workflow
1. Dataset loading and inspection
2. Data cleaning and missing-value analysis
3. Exploratory Data Analysis
4. Quality score distribution analysis
5. Correlation heatmap visualization
6. Feature engineering and quality categorization
7. Stratified train-test split
8. Model training
9. Model evaluation using accuracy, precision, recall, and F1-score
10. Confusion matrix visualization
11. Model performance comparison
12. Random Forest feature importance analysis

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- Weighted F1 Score
- Classification Report
- Confusion Matrix

### Project Files
- `Wine_Quality_Prediction.ipynb` – Complete project notebook
- `winequality-red.csv` – Dataset
- `wine_model_comparison.csv` – Model performance comparison
- `wine_quality_predictions.csv` – Actual and predicted quality categories

### Results
Three machine learning classifiers were trained and compared. The best-performing model was selected based on its weighted F1 score and other evaluation metrics.

Random Forest feature importance was used to identify the chemical properties contributing most to wine quality prediction.

### Conclusion
This project demonstrates the application of machine learning classification techniques to wine quality prediction. It includes data analysis, feature engineering, model training, evaluation, and comparison to understand how chemical properties relate to wine quality.
