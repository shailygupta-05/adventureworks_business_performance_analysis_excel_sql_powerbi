# Power BI DAX Measures | AdventureWorks Business Performance Analysis

This document contains the **7 core DAX measures** used in the final AdventureWorks Power BI dashboard. All measures reference the `master_sales` table.

## 1. Sales and Profit Measures

### Total Sales

Calculates the total sales amount recorded in the dataset.

```dax
Total Sales = SUM(master_sales[SalesAmount])
```

### Total Profit

Calculates the total profit recorded in the dataset.

```dax
Total Profit = SUM(master_sales[Profit])
```

### Total Production Cost

Calculates the total production cost of products sold.

```dax
Total Production Cost = SUM(master_sales[ProductionCost])
```

## 2. Order and Customer Measures

### Total Orders

Counts unique sales orders to avoid counting an order multiple times when it contains multiple sales records.

```dax
Total Orders = DISTINCTCOUNT(master_sales[SalesOrderNumber])
```

### Total Customers

Counts distinct customers using their customer identifiers.

```dax
Total Customers = DISTINCTCOUNT(master_sales[CustomerKey])
```

## 3. Performance Measures

### Profit Margin %

Calculates total profit as a proportion of total sales. Format this measure as a percentage.

```dax
Profit Margin % =
DIVIDE([Total Profit], [Total Sales])
```

### Avg Order Value

Calculates the average sales value per distinct order.

```dax
Avg Order Value =
DIVIDE([Total Sales], [Total Orders])
```

## Dashboard KPI Summary

The following values are rounded as displayed in the final dashboard, with filters cleared.

| KPI | Dashboard Value |
| --- | ---: |
| Total Sales | $29M |
| Total Profit | $12M |
| Total Orders | 28K |
| Total Customers | 18K |
| Profit Margin % | 41.15% |
| Avg Order Value | $1.06K |
| Total Production Cost | $17M |

## Measures Used by Dashboard Page

| Dashboard Page | KPI Measures |
| --- | --- |
| Executive Overview | Total Sales, Total Profit, Total Orders, Total Customers |
| Sales Analysis | Total Sales, Total Orders, Avg Order Value, Total Customers |
| Profit & Product Insights | Total Sales, Total Profit, Profit Margin %, Total Production Cost |

The same measures are reused in visuals to analyze sales, profit, orders and customers by year, category, subcategory, product, region and gender.

## DAX Functions Used

| Function | Purpose |
| --- | --- |
| `SUM()` | Adds numeric values. |
| `DISTINCTCOUNT()` | Counts unique identifiers. |
| `DIVIDE()` | Calculates a ratio safely; returns blank if the denominator is zero or blank. |

## Notes

- Create each measure individually using **New measure** in Power BI Desktop.
- Format sales, profit, production cost and average order value as currency; format profit margin as a percentage and counts as whole numbers.
- Measures respond dynamically to the active filter context.
- Total Profit represents the sum of the dataset's Profit column, not an independently calculated accounting net profit.
- Earlier year-over-year measures (Sales LY and Sales Growth %) are not documented here because they are not used in the final dashboard visuals.
- Formulas are based on the project's supplied DAX measure list and checked against the measures referenced in the final PBIX report layout. They were not independently executed in Power BI.
