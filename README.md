# 📊 Business Sales Dashboard -- E-Commerce Data

## 📌 Overview

This project analyzes **e-commerce sales data** to identify: -
Best-selling products\
- Sales trends over time\
- High-revenue categories

The dashboard was developed in **Power BI** using data cleaning, DAX
measures, and interactive visuals.

------------------------------------------------------------------------

## 🚀 Features

-   **KPIs**: Total Sales, Net Sales, Orders, Units Sold, AOV, YoY
    Growth\
-   **Sales Trends**: Monthly trend with Rolling 12M comparison\
-   **Category Analysis**: Revenue share by category & sub-category\
-   **Product Analysis**: Top 10 products by revenue, product
    contribution, returns rate\
-   **Interactivity**: Slicers for Date, Category, Region, and Channel\
-   **Drill-down**: Decomposition Tree for detailed category/product
    insights

------------------------------------------------------------------------

## 📂 Pages in Dashboard

### 1. **Executive Overview & Sales Trends**

-   KPI Cards (Total Sales, Net Sales, Orders, Units Sold, AOV, YoY
    Growth)\
-   Line Chart: Sales trend with rolling 12M\
-   Clustered Column: Sales by Category\
-   Treemap: Category revenue share

### 2. **Product & Category Analysis**

-   Bar Chart: Top 10 Products by Sales\
-   Matrix: Product details (Sales, Units, % of Total, Returns)\
-   Treemap: Sub-Category Sales\
-   Decomposition Tree: Sales breakdown by Category → Product → Region

------------------------------------------------------------------------

## 📐 Data Model

-   **Fact Table**: Sales (Order details with LineTotal, Quantity,
    UnitPrice)\
-   **Dimensions**: Date, Products, Customers, Categories, Region\
-   **Relationships**: Star schema (Sales fact connected to dimensions)

------------------------------------------------------------------------

## 🧮 Key DAX Measures

``` dax
Total Sales = SUM('Sales'[LineTotal])

Net Sales = [Total Sales] - SUM('Returns'[ReturnAmount])

Units Sold = SUM('Sales'[Quantity])

Orders = DISTINCTCOUNT('Sales'[OrderID])

AOV = DIVIDE([Total Sales], [Orders], 0)

Sales YoY % = 
VAR Prev = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))
RETURN DIVIDE([Total Sales] - Prev, Prev, 0)

Rolling 12M Sales = 
CALCULATE([Total Sales], DATESINPERIOD('Date'[Date], LASTDATE('Date'[Date]), -12, MONTH))

Product Rank = 
RANKX(ALL('Products'), [Total Sales], , DESC, Dense)

Product % of Sales = 
DIVIDE([Total Sales], CALCULATE([Total Sales], ALL('Products')), 0)
```

------------------------------------------------------------------------

## 🛠️ Skills Demonstrated

-   Data Cleaning in Power Query\
-   DAX Measures for KPIs, trends, rankings\
-   Interactive Dashboards with drill-through & slicers\
-   Business Storytelling with visuals

------------------------------------------------------------------------

## 📤 How to Use

1.  Open `Future_DS_01.pbix` in **Power BI Desktop**.\
2.  Use slicers (Date, Category, Region, Channel) to filter analysis.\
3.  Navigate between **2 pages**:
    -   **Overview & Trends**\
    -   **Products & Categories**\
4.  (Optional) Publish to Power BI Service → share as an app/dashboard.

------------------------------------------------------------------------

## 📈 Insights (Example)

-   Top 10 products drive majority of revenue --- focus inventory &
    marketing here.\
-   Category X shows consistent YoY growth --- allocate more budget.\
-   Region Y has high sales but also high returns --- investigate
    quality/logistics issues.
