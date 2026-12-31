# Google Play Store Analysis

## Oasis Infobyte Data Analytics Internship – Level 2 Task 4

### Project Overview
This project performs comprehensive data analysis of the Google Play Store ecosystem. It explores app categories, ratings, installs, pricing trends, and user review sentiments to understand the mobile app market.

### Objectives
- Clean and analyze Google Play Store app data.
- Explore app categories and market saturation.
- Analyze app ratings and installs.
- Compare free and paid apps.
- Estimate revenue by app category.
- Perform sentiment analysis on user reviews.
- Identify insights for developers planning to launch new apps.

### Dataset
The project uses two datasets:

1. Google Play Store Apps Dataset
2. Google Play Store User Reviews Dataset

Source: [Google Play Store Dataset – Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps)

### Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- TextBlob
- Plotly
- Jupyter Notebook

### Project Workflow
1. Load the app and review datasets.
2. Inspect dataset structure and missing values.
3. Remove duplicates and handle missing data.
4. Clean Installs, Price, and Size columns.
5. Analyze app distribution across categories.
6. Explore ratings and category-wise average ratings.
7. Analyze app size and number of installs.
8. Compare free and paid applications.
9. Analyze paid app price distribution.
10. Estimate revenue by category.
11. Perform sentiment analysis using TextBlob.
12. Analyze sentiment across app categories.
13. Create interactive visualizations using Plotly.
14. Generate data-driven insights.

### Analysis Performed

#### Category Analysis
Analyzed app distribution across categories to identify highly saturated categories.

#### Ratings Analysis
Explored app rating distribution and average ratings by category.

#### Size and Installs Analysis
Studied the relationship between app size and number of installs.

#### Pricing Analysis
Compared free and paid apps and examined the price distribution of paid applications.

#### Revenue Estimation
Estimated revenue using app price multiplied by reported installs. This is an approximate estimate, not actual developer revenue.

#### Sentiment Analysis
Classified user reviews into:
- Positive
- Negative
- Neutral

TextBlob was used to calculate sentiment polarity.

### Visualizations
- App distribution by category
- Rating distribution
- Average rating by category
- App size vs installs scatter plot
- Free vs paid app pie chart
- Paid app price distribution
- Estimated revenue by category
- Overall sentiment distribution
- Sentiment by category
- Interactive Plotly scatter plot

### Output Files
- `Google_PlayStore_Analysis.ipynb` – Complete analysis notebook
- `cleaned_playstore_apps.csv` – Cleaned apps dataset
- `playstore_sentiment_analysis.csv` – Sentiment analysis results
- `playstore_category_summary.csv` – Category-level summary

### Conclusion
This project provides insights into the Google Play Store market by analyzing app categories, ratings, pricing, installs, and user sentiment.

The analysis can help developers understand market competition, user satisfaction, and potential revenue opportunities before launching a new application.
