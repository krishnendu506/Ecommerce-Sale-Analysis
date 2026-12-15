# E-Commerce Sales & Business Performance Analysis

An end-to-end Data Analytics project focused on analyzing
e-commerce sales, customer behaviour, product performance,
profitability, regional sales, delivery operations and
business performance using Python, SQL and interactive
data visualization.

---

## 1. Project Overview

The main objective of this project is to transform raw
e-commerce data into meaningful business insights.

This project follows a complete data analytics workflow:

- Data Collection
- Data Understanding
- Data Cleaning
- Data Manipulation
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Data Visualization
- SQL Business Analysis
- Interactive Dashboard Development
- Business Interpretation
- Data-Driven Recommendations

The project helps understand business performance and
identify opportunities for improvement.

## 2. Project Objectives

1. Analyze overall sales and revenue performance.
2. Identify high-performing product categories.
3. Understand customer purchasing behaviour.
4. Identify repeat and one-time customers.
5. Analyze monthly sales trends.
6. Evaluate product profitability.
7. Analyze state-wise business performance.
8. Understand payment method distribution.
9. Evaluate delivery performance.
10. Generate actionable business recommendations.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| MySQL | SQL-based business analysis |
| HTML | Dashboard structure |
| CSS | Dashboard styling |
| JavaScript | Dashboard interactivity |
| Jupyter Notebook | Analysis environment |
| Git & GitHub | Version control |

## 4. Dataset Description

The project uses an e-commerce dataset containing
information about:

- Orders
- Customers
- Products
- Product categories
- Prices and discounts
- Revenue and estimated profit
- Payment methods
- Delivery performance
- Customer reviews
- Sales channels

Important columns include:

| Column | Description |
|---|---|
| order_id | Unique order identifier |
| customer_id | Customer identifier |
| product_category | Product category |
| product_name | Product name |
| quantity | Quantity purchased |
| unit_price | Price per unit |
| total_price | Transaction line value |
| profit | Estimated profit |
| customer_state | Customer location |
| payment_method | Payment method |
| delivery_status | Delivery status |
| review_score | Customer rating |

## 5. Project Workflow

### Step 1: Data Loading

Load the dataset using Pandas.

```python
import pandas as pd
import numpy as np

df = pd.read_csv("data/raw/original_dataset.csv")

df.head()
df.shape
df.info()
```

### Step 2: Data Understanding

Inspect:

- Dataset dimensions
- Column names
- Data types
- Statistical summaries
- Missing values
- Duplicate records

```python
df.shape
df.info()
df.describe()
df.isnull().sum()
df.duplicated().sum()
```

### Step 3: Data Cleaning

Perform:

- Missing value treatment
- Duplicate removal
- Data type correction
- Date conversion
- Inconsistent value handling
- Outlier investigation

### Step 4: Feature Engineering

Create useful features such as:

- Order year
- Order month
- Order quarter
- Customer age group
- Quantity category
- Delivery delay days
- Profit margin percentage
- Order revenue

### Step 5: Exploratory Data Analysis

Perform EDA to identify:

- Overall sales performance
- Monthly revenue trends
- Category-wise revenue
- State-wise sales
- Customer spending patterns
- Top-selling products
- Product profitability
- Delivery performance
- Payment trends
- Customer satisfaction

### Step 6: Statistical Analysis

Use statistical techniques such as:

- Mean
- Median
- Mode
- Standard deviation
- Variance
- Quartiles
- IQR
- Correlation
- Distribution analysis
- Outlier detection

### Step 7: Data Visualization

Create visualizations using Matplotlib and Seaborn.

| Business Analysis | Visualization |
|---|---|
| Monthly sales trend | Line chart |
| Category revenue | Bar chart |
| Customer age distribution | Histogram |
| Product profitability | Bar chart |
| Delivery delay distribution | Box plot |
| Numerical relationships | Scatter plot |
| Correlation analysis | Heatmap |

### Step 8: SQL Analysis

Import the cleaned dataset into MySQL.

Perform business analysis using:

- SELECT
- WHERE
- GROUP BY
- HAVING
- ORDER BY
- Aggregate functions
- Subqueries
- CTEs
- Window functions
- RANK()
- DENSE_RANK()
- LAG()

### Step 9: Interactive Dashboard

The dashboard presents business performance through:

- KPI cards
- Revenue analysis
- Customer analysis
- Product analysis
- Regional analysis
- Delivery analysis
- Payment analysis
- Interactive filters

Dashboard filters should update relevant KPIs and charts.

### Step 10: Business Interpretation

Translate analytical findings into business recommendations.

Examples:

- Improve inventory planning for high-demand products.
- Investigate low-margin product categories.
- Develop customer retention strategies.
- Improve delivery operations in delayed regions.
- Monitor underperforming sales channels.

Recommendations must be validated against the actual data.

## 6. Key Business KPIs

| KPI | Formula |
|---|---|
| Total Revenue | Sum of order revenue |
| Total Orders | Count of distinct order IDs |
| Unique Customers | Count of distinct customer IDs |
| Average Order Value | Revenue / Unique Orders |
| Profit Margin | Profit / Revenue × 100 |
| Repeat Customer Rate | Repeat Customers / Total Customers × 100 |
| Revenue Growth | (Current − Previous) / Previous × 100 |

## 7. How to Run the Project

### Requirements

Install Python and Jupyter Notebook.

Install the required libraries:

```bash
pip install -r requirements.txt
```

### Run Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks folder and execute the notebooks
in numerical order.

### Run SQL Analysis

1. Open MySQL Workbench.
2. Create the project database.
3. Import the processed dataset.
4. Open SQL files from the sql folder.
5. Execute the queries.

### Run the Dashboard

1. Open the dashboard folder.
2. Open index.html in Chrome or Edge.
3. Upload the supported dataset.
4. Apply filters.
5. Explore the KPIs and visualizations.

Check the dashboard README for library and browser requirements.

## 8. Business Value

This project demonstrates how data analytics can support:

- Revenue monitoring
- Customer retention
- Product performance evaluation
- Inventory planning
- Delivery improvement
- Payment analysis
- Business decision-making

## 9. Project Limitations

- The dataset may not represent a real company's complete operations.
- Profit figures should be treated as estimates where applicable.
- Correlation does not establish causation.
- Business recommendations require validation before implementation.
- Dashboard insights depend on the quality of uploaded data.

## 10. Future Improvements

- AI-powered report interpretation
- Voice-based business insight explanation
- Automated anomaly detection
- Predictive sales forecasting
- Customer segmentation
- Machine learning-based business recommendations
- Database integration
- Automated dashboard refresh

## 11. Author

**Project:** E-Commerce Sales & Business Performance Analysis

**Domain:** Data Analytics

**Tools:** Python, Pandas, NumPy, SQL, Matplotlib,
Seaborn, HTML, CSS and JavaScript.

---

## Conclusion

This project demonstrates an end-to-end data analytics
workflow, from raw data preparation to business insights
and interactive visualization.

It provides practical experience in data manipulation,
exploratory analysis, statistical analysis, SQL querying,
dashboard development and business interpretation.
