# Sentiment Analysis on IMDb Movie Reviews

## Project Overview
This project focuses on building a machine learning model to classify movie reviews as positive or negative using Natural Language Processing (NLP) techniques. The IMDb movie review dataset is used to analyse public opinions and predict sentiment.

## Objective
- Perform sentiment analysis on movie reviews.
- Preprocess and clean text data.
- Convert text into numerical features using TF-IDF.
- Train and compare two machine learning classifiers.
- Evaluate model performance using multiple metrics.
- Analyse misclassified reviews.

## Dataset
**Dataset Name:** IMDb Movie Reviews Dataset

The dataset contains 50,000 movie reviews labelled as positive or negative.

Dataset columns:
- `review` — Textual movie review.
- `sentiment` — Sentiment label (positive or negative).

## Tools and Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK concepts / Text Preprocessing
- Matplotlib
- Seaborn
- WordCloud
- Jupyter Notebook

## Project Workflow
1. Load and inspect the IMDb dataset.
2. Check missing values and duplicate records.
3. Remove duplicate reviews.
4. Perform text preprocessing:
   - Lowercase conversion
   - HTML tag removal
   - Punctuation and number removal
   - Stopword removal
   - Tokenisation
5. Convert text into numerical features using TF-IDF Vectorizer.
6. Split the dataset into 80% training and 20% testing data.
7. Train two classification models:
   - Multinomial Naive Bayes
   - Logistic Regression
8. Evaluate models using:
   - Accuracy
   - Precision
   - Recall
   - F1-score
   - Confusion Matrix
9. Visualise sentiment distribution and model performance.
10. Generate positive and negative word clouds.
11. Perform error analysis on misclassified reviews.
12. Save the cleaned dataset and model comparison outputs.

## Model Evaluation
The performance of Naive Bayes and Logistic Regression is compared using accuracy, precision, recall, and F1-score to identify the better-performing model.

## Visualisations
- Sentiment Distribution Chart
- Model Performance Comparison
- Confusion Matrices
- Positive Sentiment Word Cloud
- Negative Sentiment Word Cloud

## Output Files
- `Sentiment_Analysis.ipynb` — Complete notebook with code and analysis.
- `IMDB Dataset.csv` — Original dataset.
- `cleaned_imdb_reviews.csv` — Cleaned dataset.
- `sentiment_model_comparison.csv` — Performance comparison of models.
- `misclassified_reviews.csv` — Examples of incorrectly classified reviews.

## Conclusion
This project demonstrates the use of Natural Language Processing and machine learning for sentiment classification. Naive Bayes and Logistic Regression models are trained and evaluated to identify positive and negative movie reviews. The results can be used for understanding customer feedback and public opinion.

