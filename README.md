# E-commerce Data Analysis

## Project Overview
This project focuses on cleaning, preprocessing, and exploring an e-commerce retail transactions dataset using Python.

The main goal is to improve data quality, handle missing and inconsistent values, create meaningful features, and explore sales and customer purchasing behavior.

## Tools & Libraries
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
ecommerce-data-analysis/
│
├── ecommerce-data-cleaning.ipynb
├── ecommerce_retail_transactions_raw.csv
└── README.md
```

## Project Steps

### 1. Data Cleaning
- Checked data types and missing values.
- Identified and removed duplicate records.
- Standardized text values and formatting.
- Converted order dates to datetime format.
- Standardized payment methods and country names.
- Handled missing values in selected columns.

### 2. Outlier Detection
- Used descriptive statistics and boxplots.
- Applied the IQR method to identify outliers.
- Investigated unusual product prices before deciding how to handle them.
- Removed records with negative quantities.

### 3. Feature Engineering
Created new features:
- `Total_Price`
- `Discount_Amount`
- `Final_Price`
- `Year`
- `Month`

### 4. Exploratory Data Analysis (EDA)
Explored:
- Sales by country and city.
- Product sales by location.
- Top customers by spending.
- Customer order frequency.
- Best-selling products.
- Payment method distribution.
- Sales by product category.
- Relationship between discounts and total prices.
- Correlation between numerical variables.

### 5. Data Transformation
- Applied one-hot encoding to selected categorical variables.
- Prepared the dataset for further analysis.

## Visualizations

The project includes:
- Bar charts
- Histograms
- Pie charts
- Boxplots
- Correlation heatmaps
- Scatter plots

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/Arm1ta/ecommerce-data-analysis.git
```

2. Install the required libraries:

```bash
pip install pandas matplotlib seaborn jupyter
```

3. Make sure the dataset file `ecommerce_retail_transactions_raw.csv` is in the project directory.

4. Open the notebook:

```bash
jupyter notebook ecommerce-data-cleaning.ipynb
```

## Key Learning Outcomes

- Data cleaning and preprocessing.
- Handling missing and duplicate values.
- Outlier detection using the IQR method.
- Feature engineering with Pandas.
- Exploratory Data Analysis (EDA).
- Data visualization.
- Categorical data encoding.
