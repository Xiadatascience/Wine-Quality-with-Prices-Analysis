# Wine Quality with Prices - Analysis

This project analyzes the relationship between wine quality, chemical properties, and price using data science and machine learning techniques.

## Project Structure

- **Assignment2_machinelearning_xia (2).ipynb**: Main Jupyter notebook containing all code for data cleaning, EDA, feature engineering, and regression modeling.
- **Wine_Quality_with_Prices.csv**: Dataset containing wine samples with chemical properties, quality, and price.
- **README.md**: Project documentation.

## Workflow Overview

1. **Data Cleaning**
   - Check for missing values, duplicates, and inappropriate column names.
   - Impute missing values using mean or mode.
   - Encode categorical variables (`Popular`, `quality`).
   - Detect and handle outliers.

2. **Exploratory Data Analysis (EDA)**
   - Generate summary statistics.
   - Visualize feature distributions and relationships (histograms, scatter plots).
   - Analyze correlations using heatmaps.

3. **Feature Engineering**
   - Create new features such as `alcohol_level` and `ph_category`.
   - Normalize and standardize numerical features.

4. **Regression Modeling**
   - Split data into training and test sets.
   - Build and evaluate regression models (Linear Regression, etc.) using pipelines.

## How to Run

1. Open [Assignment2_machinelearning_xia (2).ipynb](Assignment2_machinelearning_xia%20(2).ipynb) in Jupyter Notebook or Google Colab.
2. Make sure [Wine_Quality_with_Prices.csv](Wine_Quality_with_Prices.csv) is in the same directory.
3. Run all cells in order to reproduce the analysis and results.

## Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- scipy

Install requirements with:
```sh
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

## Results & Insights

- Alcohol content is the strongest positive correlate with price.
- Sulphates and citric acid show moderate positive correlation with price.
- The regression model predicts wine prices based on chemical features and quality.

## Author
Xia Cheng

---
