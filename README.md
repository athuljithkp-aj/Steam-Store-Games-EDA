
# Steam Store Games – Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on Exploratory Data Analysis (EDA) of Steam Store Games data.

The main objective is to explore game prices, genres, supported platforms, ratings, playtime, and release years to identify useful patterns and insights.

## 🎯 Project Objectives

- Analyze Steam game prices.
- Explore popular game genres.
- Compare free and paid games.
- Analyze supported gaming platforms.
- Understand game ratings.
- Explore game release trends.
- Study correlations between numerical features.

## 📊 Dataset Information

- Dataset: Steam Store Games
- Original Dataset: 27,075 rows and 18 columns
- Final Dataset: 20,000 rows and 15 columns
- Data Source: Kaggle

## 🛠️ Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## 🧹 Data Preparation

- Checked missing values.
- Checked duplicate records.
- Removed unnecessary columns.
- Handled missing values.
- Converted release dates into datetime format.
- Selected 20,000 rows for analysis.

## 📈 Exploratory Data Analysis

The following visualizations were created:

1. Top 10 Game Genre Combinations
2. Price Distribution
3. Free vs Paid Games
4. Games Released by Year
5. Supported Platforms
6. Positive vs Negative Ratings
7. Positive Ratings Distribution
8. Correlation Heatmap
9. Price vs Positive Ratings

## 📊 Visualizations

### 1. Top 10 Game Genre Combinations
![Genre Analysis](visualizations/01_genre_analysis.png)

### 2. Price Distribution
![Price Distribution](visualizations/02_price_distribution.png)

### 3. Free vs Paid Games
![Free vs Paid](visualizations/03_free_vs_paid.png)

### 4. Games Released by Year
![Release Year](visualizations/04_release_year.png)

### 5. Supported Platforms
![Supported Platforms](visualizations/05_supported_platforms.png)

### 6. Positive vs Negative Ratings
![Ratings Scatter](visualizations/06_ratings_scatter.png)

### 7. Correlation Heatmap
![Correlation Heatmap](visualizations/07_correlation_heatmap.png)

### 8. Price vs Positive Ratings
![Price vs Ratings](visualizations/08_price_vs_ratings.png)

## 🔍 Key Findings

- Most games in the dataset are paid.
- Windows is the most widely supported platform.
- 2018 recorded the highest number of game releases.
- Most games have relatively lower prices.
- Positive and negative ratings show a moderate positive correlation.
- Game price has a very weak correlation with positive ratings.

## 📁 Project Structure

```text
Steam-Store-Games-EDA/
│
├── dataset/
│   └── steam.csv
│
├── notebook/
│   └── Steam_EDA.ipynb
│
├── visualizations/
│   ├── 01_genre_analysis.png
│   ├── 02_price_distribution.png
│   ├── 03_free_vs_paid.png
│   ├── 04_release_year.png
│   ├── 05_supported_platforms.png
│   ├── 06_ratings_scatter.png
│   ├── 07_correlation_heatmap.png
│   └── 08_price_vs_ratings.png
│
└── README.md
```

## 👨‍💻 Author

Athuljith

Data Science Student

## 📌 Conclusion

This project helped me improve my skills in data cleaning, Exploratory Data Analysis, data visualization, and extracting meaningful insights from real-world datasets.

This is an EDA-only project. No machine learning model was developed.
