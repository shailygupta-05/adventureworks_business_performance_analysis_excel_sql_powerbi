# 🚲 AdventureWorks Business Performance Analysis | Excel, SQL & Power BI

## 📌 Project Overview

This end-to-end data analytics project focuses on analyzing AdventureWorks sales data to evaluate business performance, sales trends, product profitability and customer distribution.

The project uses Microsoft Excel, SQL and Power BI to transform sales data into meaningful business insights and support data-driven decision-making.

An interactive Power BI dashboard was developed to provide a comprehensive overview of business performance across products, categories, customers, regions and time periods.

---

## 🎯 Business Problem & Objectives

Businesses need to monitor sales performance, evaluate profitability and identify high-performing products and markets to support effective business strategies.

The primary objectives of this project are:

- Monitor overall sales, profit, orders and customer performance.
- Analyze historical sales trends.
- Evaluate sales distribution across product categories, subcategories and regions.
- Identify the top-performing products by sales and profit.
- Compare profitability and profit margins across regions.
- Develop an interactive dashboard for business performance monitoring.

---

## 📂 About the Dataset

| Attribute | Description |
|---|---|
| Dataset | AdventureWorks |
| Industry | Manufacturing & Retail |
| Sales Period | 2010–2014 |
| Total Orders | Approximately 28,000 |
| Total Customers | Approximately 18,000 |
| Product Categories | Bikes, Accessories and Clothing |
| Master Table | master_sales |

### Key Data Fields

| Column Name | Description |
|---|---|
| SalesOrderNumber | Sales order identifier |
| CustomerKey | Customer identifier |
| Dates | Transaction date |
| ProductName | Product name |
| Category | Product category |
| SubCategory | Product subcategory |
| Region | Sales region |
| Gender | Customer gender |
| SalesAmount | Sales revenue |
| ProductionCost | Product production cost |
| Profit | Recorded profit |

---

## 🛠️ Tools & Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Data exploration, preparation and validation |
| SQL | Data integration, analytical queries and aggregation |
| Power BI | Data modeling, interactive dashboards and visualization |
| DAX | KPI calculations and analytical measures |
| GitHub | Project documentation and portfolio management |

---

## 🔄 Project Workflow

### 1. Data Exploration & Preparation – Excel

- Reviewed the source datasets and their structure.
- Examined data types, missing values and inconsistencies.
- Prepared data for further integration and analysis.

### 2. Data Integration & Analysis – SQL

- Integrated the required sales, product and customer information.
- Prepared a consolidated master sales dataset.
- Performed SQL queries and data aggregation.
- Analyzed sales performance, product profitability and regional distribution.

### 3. Dashboard Development – Power BI

- Imported the master sales dataset into Power BI.
- Developed reusable DAX measures.
- Created three interactive analytical dashboard pages.
- Implemented Year and Category slicers and page navigation.
- Maintained a consistent layout with four KPIs and four charts on every page.

### 4. Business Insights & Reporting

- Interpreted sales and profitability patterns.
- Identified high-performing regions and products.
- Evaluated customer and order distribution.
- Developed business recommendations based on analytical findings.

---

## 📊 Key Performance Indicators (KPIs)

### Executive Overview

| KPI | Value |
|---|---:|
| Total Sales | 29M |
| Total Profit | 12M |
| Total Orders | 28K |
| Total Customers | 18K |

### Sales Analysis

| KPI | Value |
|---|---:|
| Total Sales | 29M |
| Total Orders | 28K |
| Average Order Value | 1.06K |
| Total Customers | 18K |

### Profit & Product Insights

| KPI | Value |
|---|---:|
| Total Sales | 29M |
| Total Profit | 12M |
| Profit Margin | 41.15% |
| Total Production Cost | 17M |

*Note: Values are rounded according to their display in the Power BI dashboard. M represents millions and K represents thousands.*

---

## 🧮 DAX Measures

The dashboard uses seven core DAX measures for business performance analysis.

```dax
Total Sales =
SUM(master_sales[SalesAmount])
```

```dax
Total Profit =
SUM(master_sales[Profit])
```

```dax
Total Orders =
DISTINCTCOUNT(master_sales[SalesOrderNumber])
```

```dax
Total Customers =
DISTINCTCOUNT(master_sales[CustomerKey])
```

```dax
Profit Margin % =
DIVIDE([Total Profit], [Total Sales])
```

```dax
Avg Order Value =
DIVIDE([Total Sales], [Total Orders])
```

```dax
Total Production Cost =
SUM(master_sales[ProductionCost])
```

---

## 📈 Power BI Dashboard

The Power BI dashboard consists of three analytical pages, each containing four KPI cards and four visualizations.

### 1. Executive Overview

Provides a consolidated view of business performance, including total sales, profit, orders and customers.

**Visualizations:**

- Sales Trend Over Time
- Sales vs Profit
- Orders by Region
- Customers by Gender

**Interactive Filters:**

- Year
- Product Category

![Executive Overview](images/Executive_Overview_Final.png)

---

### 2. Sales Analysis Dashboard

Evaluates sales performance across product categories, subcategories, geographical regions and individual products.

**Visualizations:**

- Sales by Category
- Sales by Subcategory
- Sales by Region
- Top 5 Products by Sales

![Sales Analysis Dashboard](images/Sales_Analysis_Final.png)

---

### 3. Profit & Product Insights Dashboard

Evaluates business profitability, production costs, high-performing products and regional profit margins.

**Visualizations:**

- Profit by Category
- Profit by Subcategory
- Top 5 Products by Profit
- Profit Margin % by Region

![Profit and Product Insights](images/Profit_and_Product_Insights_Final.png)

---

## 💡 Key Business Insights

### Overall Business Performance

- The business recorded approximately **29 million in sales** and **12 million in profit**.
- Approximately **28,000 distinct orders** were recorded across **18,000 distinct customers**.
- The overall profit margin was **41.15%**.
- The average order value was approximately **1,060**.

### Sales Trends

- **2013** recorded the highest annual sales of approximately **16.35 million**, with a profit of **6.77 million**.
- Sales amounted to approximately **7.08 million in 2011** and **5.84 million in 2012**.
- The dataset recorded considerably lower sales in 2010 and 2014. The completeness of these periods should be verified before interpreting the difference as business growth or decline.

### Product Performance

- The **Bikes** category contributed **96.46% of total sales**, representing the major revenue source.
- Road Bikes generated approximately **15 million in sales**, followed by Mountain Bikes at **10 million**.
- Mountain-200 Black, 46 was the highest-performing individual product by sales, generating approximately **1.37 million**.
- All five top-performing products by sales belonged to Mountain-200 variants.

### Regional Performance

- Australia was the leading sales region, generating approximately **9.1 million in sales** and recording **6.7K orders**.
- Southwest ranked second in sales, generating approximately **5.7 million**.
- Australia, Southwest and Northwest were among the leading regions by order volume.

### Profitability Insights

- The Bikes category generated approximately **11.5 million in profit**, making it the largest contributor to overall profitability.
- Road Bikes and Mountain Bikes contributed approximately **6 million** and **5 million** in profit, respectively.
- Mountain-200 Black, 46 was also the highest-performing individual product by profit, generating approximately **0.63 million**.
- Central recorded the highest displayed profit margin of approximately **45%**, although its sales and order volumes were comparatively low.
- Higher profit margins do not necessarily indicate higher total profitability.

### Customer Insights

- The customer gender distribution was nearly balanced.
- Male customers accounted for **50.59%**, while female customers accounted for **49.41%** of the displayed customer distribution.

---

## 📋 Business Recommendations

- Maintain focus on high-performing product categories, particularly Bikes.
- Monitor inventory and product demand for bestselling Mountain-200 variants.
- Explore sales opportunities in Accessories and Clothing to reduce dependence on a single product category.
- Evaluate opportunities to expand sales in regions with lower revenue contributions.
- Monitor production costs and profit margins alongside total sales.
- Consider sales volume and total profit when evaluating regional profitability.

---

## 🔍 Analytical Considerations

- This project represents descriptive analysis of historical AdventureWorks data.
- Dashboard values are rounded for presentation.
- Order counts and customer counts are calculated using distinct identifiers.
- Profitability is based on the Profit field available in the dataset and should not automatically be interpreted as net accounting profit.
- Annual comparisons depend on the completeness of the data available for each year.

---

## 🏆 Project Outcome & Conclusion

This project demonstrates an end-to-end business intelligence workflow, from data preparation and SQL-based analysis to DAX calculations and interactive Power BI dashboard development.

The dashboard provides a structured view of overall business performance, sales trends, product profitability and customer distribution.

The analysis identifies high-performing products and regions, highlights revenue concentration and supports informed business discussions related to sales strategies, product management and profitability.

---

## 📁 Repository Structure

```text
adventureworks_business_performance_analysis_excel_sql_powerbi/
│
├── dashboard/
│   └── Power BI Dashboard
│
├── data/
│   └── AdventureWorks Datasets
│
├── images/
│   ├── Executive_Overview_Final.png
│   ├── Sales_Analysis_Final.png
│   └── Profit_and_Product_Insights_Final.png
│
├── report/
│   └── Project Report
│
├── scripts/
│   └── SQL Scripts
│
└── README.md
```

---

## 🚀 How to Use This Project

1. Download or clone the repository.
2. Explore the AdventureWorks datasets.
3. Execute the relevant SQL scripts.
4. Open the Power BI dashboard in Power BI Desktop.
5. Explore the dashboard pages using the interactive navigation and filters.
6. Review the project documentation and business insights.

---

## 👩‍💻 Skills Demonstrated

- Data Cleaning & Preparation
- Exploratory Data Analysis
- SQL Queries & Data Integration
- Data Modeling
- DAX Measures
- KPI Development
- Power BI Dashboard Development
- Sales & Profitability Analysis
- Business Intelligence
- Data Visualization & Reporting

---

## 👤 Author

**Shaily Gupta**

Data Analyst | Excel | SQL | Power BI

- [LinkedIn](https://www.linkedin.com/in/shailygupta05/)
- [GitHub](https://github.com/shailygupta-05)
