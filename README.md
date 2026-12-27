# Rossmann Store Sales Forecasting

## Project Overview

This project focuses on predicting daily sales across Rossmann drug stores using historical sales data, store characteristics, promotional activities, and calendar information.

The objective is to develop a Machine Learning model that can forecast future sales and identify the key factors influencing retail performance.

The project combines **Exploratory Data Analysis (EDA), SQL Analytics, Feature Engineering, and Machine Learning** to solve a real-world retail forecasting problem.

## Business Problem

Accurate sales forecasting is essential for retail businesses to optimize inventory, workforce planning, and promotional strategies.

Rossmann operates more than 1,000 stores across different locations. Predicting daily sales can help the business:

- Improve inventory management.
- Understand the impact of promotional campaigns.
- Identify seasonal and weekly sales patterns.
- Support better business planning and decision-making.

## Objectives

- Perform Exploratory Data Analysis to understand sales patterns.
- Identify relationships between promotions, holidays, store characteristics, and sales.
- Use SQL to perform business-oriented data analysis.
- Engineer meaningful features for sales prediction.
- Build and evaluate Machine Learning regression models.
- Identify important factors influencing sales performance.

## Dataset

The dataset is obtained from the [Rossmann Store Sales – Kaggle Competition](https://www.kaggle.com/competitions/rossmann-store-sales).

It contains three primary files:

| File | Description |
|---|---|
| train.csv | Historical sales data |
| test.csv | Data for future sales prediction |
| store.csv | Store-level information |

### Important Features

| Feature | Description |
|---|---|
| Store | Unique store identifier |
| Date | Sales transaction date |
| DayOfWeek | Day of the week |
| Sales | Daily sales (Target Variable) |
| Customers | Number of customers |
| Promo | Promotional activity indicator |
| StateHoliday | State holiday indicator |
| SchoolHoliday | School holiday indicator |
| StoreType | Type of store |
| Assortment | Assortment level |

## Technologies Used

- **Programming:** Python
- **Libraries:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Database:** SQL (SQLite)
- **Machine Learning:** Scikit-learn
- **Environment:** Google Colab, Jupyter Notebook

## Project Workflow

### 1. Data Understanding and Cleaning
- Dataset inspection and structural analysis.
- Missing-value and duplicate analysis.
- Data type conversion.
- Identification of unusual observations.

### 2. Exploratory Data Analysis (EDA)
- Sales distribution analysis.
- Daily and monthly sales trends.
- Promotion impact on sales.
- Holiday-related sales patterns.
- Store type and assortment analysis.
- Competition distance analysis.

### 3. SQL Analytics
Performed business-oriented analysis using SQL, including:
- Aggregations using GROUP BY.
- Filtering using WHERE.
- Joining sales and store datasets.
- Conditional analysis using CASE WHEN.
- Common Table Expressions (CTEs).
- Window functions and store rankings.

### 4. Feature Engineering
- Extracting year, month, day, and weekday from dates.
- Creating weekend indicators.
- Calculating competition duration.
- Identifying active promotional periods.
- Encoding categorical variables.

### 5. Machine Learning
- Establishing a baseline model.
- Training regression models.
- Using chronological train-validation splitting.
- Comparing model performance.

### 6. Model Evaluation

The following evaluation metrics are considered:

- RMSPE (Root Mean Square Percentage Error)
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)

## Important Modelling Considerations

- Customers is excluded from the final prediction features because it is unavailable in the test dataset.
- Chronological validation is used to avoid unrealistic random train-test splitting.
- Closed stores are handled separately because their sales are zero.
- Model performance is evaluated using historical validation data.

## Repository Structure

```text
Rossmann-Store-Sales/
│
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── store.csv
│
├── Rossmann_Store_Sales_End_to_End.ipynb
│
├── README.md
│
└── requirements.txt
```

## Expected Outcomes

- Understanding retail sales patterns and business drivers.
- Quantifying the relationship between promotions and sales.
- Developing a forecasting model using Machine Learning.
- Translating analytical findings into actionable business insights.

## Future Improvements

- Experiment with XGBoost and LightGBM.
- Perform hyperparameter optimization.
- Develop advanced lag-based and rolling-window features.
- Build an interactive sales analytics dashboard.
- Improve forecasting performance through model comparison.

## Author

**Kavya**

Aspiring Data Scientist | Python | SQL | Machine Learning | Data Analytics
