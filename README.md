# 🌍 Global Superstore – Exploratory Data Analysis

An end-to-end Exploratory Data Analysis (EDA) project using Python to investigate global retail sales, profitability, customer segments, product categories and business trends.

## 📌 Project Overview

This project explores the Global Superstore dataset to identify meaningful patterns, relationships and business insights through statistical analysis and data visualization.

The analysis focuses on understanding business performance across different markets, product categories, customer segments and shipping operations.

## 🎯 Project Objectives

- Understand the dataset structure and characteristics.
- Perform data quality assessment and preprocessing.
- Analyze numerical and categorical variables.
- Identify relationships between business metrics.
- Explore sales and profitability trends.
- Generate meaningful business insights and recommendations.

## 📊 Dataset Overview

| Attribute | Details |
|---|---:|
| Total Records | 51,290 |
| Total Columns | 27 |
| Countries | 147 |
| Unique Customers | 4,873 |
| Unique Orders | 25,035 |
| Analysis Period | 2011–2014 |

## 🛠️ Tools & Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 📈 Key Performance Indicators

| Business Metric | Value |
|---|---:|
| Total Sales | 12,642,905 |
| Total Profit | 1,467,457.29 |
| Total Quantity Sold | 178,312 |
| Unique Orders | 25,035 |
| Overall Profit Margin | 11.61% |

## 🔍 Analysis Performed

1. Data Loading and Inspection
2. Data Cleaning and Quality Assessment
3. Univariate Analysis
4. Bivariate Analysis
5. Multivariate Analysis
6. Correlation Analysis
7. Business Performance Analysis
8. Key Insights and Recommendations

## 💡 Key Business Insights

- Technology generated the highest total sales among product categories.
- APAC recorded the highest sales among markets.
- Consumer was the leading customer segment by sales.
- 2014 recorded the highest annual sales.
- Technology achieved the highest category profit margin at 13.99%.
- Furniture recorded the lowest category profit margin at 6.94%.
- Discounts showed a negative relationship with profit.


## 📉 Visualizations

### 1. Correlation Heatmap
![Correlation Heatmap](visualizations/correlation_heatmap.png)

### 2. Sales vs Profit
![Sales vs Profit](visualizations/sales_profit_scatter.png)

### 3. Discount vs Profit
![Discount vs Profit](visualizations/discount_profit_scatter.png)

### 4. Sales by Category
![Sales by Category](visualizations/sales_by_category.png)

### 5. Sales by Market
![Sales by Market](visualizations/sales_by_market.png)

### 6. Sales by Customer Segment
![Sales by Segment](visualizations/sales_by_segment.png)

### 7. Year-wise Sales and Profit
![Yearly Sales and Profit](visualizations/yearly_sales_profit.png)

### 8. Category vs Customer Segment
![Category Segment Heatmap](visualizations/category_segment_heatmap.png)

### 9. Shipping Duration by Shipping Mode
![Shipping Duration](visualizations/shipping_duration_boxplot.png)

Explore the complete collection in the [Visualizations folder](visualizations/).

## 📁 Project Structure

HorizonTechX_Global-Superstore-EDA/
│
├── Global_Superstore_EDA.ipynb
├── README.md
├── requirements.txt
│
├── visualizations/
│   ├── correlation_heatmap.png
│   ├── sales_profit_scatter.png
│   ├── discount_profit_scatter.png
│   ├── sales_by_category.png
│   ├── sales_by_market.png
│   ├── sales_by_segment.png
│   ├── yearly_sales_profit.png
│   ├── category_segment_heatmap.png
│   └── shipping_duration_boxplot.png
│
└── report/
    └── Global_Superstore_EDA_Final.pdf
    
## 🚀 How to Run

1. Open the Jupyter Notebook using Google Colab.
2. Upload the Global Superstore dataset ZIP file when prompted.
3. Install the required Python libraries if necessary.
4. Execute the notebook cells sequentially.
5. Explore the generated analysis and visualizations.

Install dependencies locally using:

```bash
pip install -r requirements.txt
```

## 📄 Project Deliverables

- [EDA Jupyter Notebook](Global_Superstore_EDA.ipynb)
- [Complete EDA Report (PDF)](report/Global_Superstore_EDA_Final.pdf)
- [Project Visualizations](visualizations/)
- [Python Dependencies](requirements.txt)

## 📝 Conclusion

This project demonstrates the application of Exploratory Data Analysis techniques to transform raw retail transaction data into meaningful business insights.

Through statistical summaries, data visualization and correlation analysis, the project highlights important patterns in sales, profitability, customer behaviour and business performance.

The project strengthened practical skills in Python-based data analysis, data exploration, visualization and analytical interpretation.

---

**Project Category:** Data Analytics | Exploratory Data Analysis

**Tools:** Python | Pandas | NumPy | Matplotlib | Seaborn

**Repository:** Global Superstore EDA
