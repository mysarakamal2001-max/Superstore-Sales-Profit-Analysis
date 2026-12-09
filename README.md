# Superstore Sales & Profit Analysis

### End-to-End Data Analytics Portfolio Project
**SQL Server | Microsoft Excel | Power BI**

---

## 1. Project Overview

This project is an end-to-end business intelligence and data analytics project based on Superstore sales data.

The objective is to analyze sales performance, profitability, customer behavior, product categories, subcategories, and regional performance.

The project uses SQL Server for data preparation and business analysis, Microsoft Excel for formula-based analysis and interactive reporting, and Power BI for business intelligence and data visualization.

The final goal is to transform raw sales data into meaningful business insights that support better decision-making.

## 2. Project Objectives

The analysis focuses on answering the following business questions:

1. What are the overall sales, profit, and profit margin?
2. Which product categories and subcategories generate the highest profit?
3. Which regions perform best in terms of sales and profitability?
4. Which subcategories generate losses?
5. How do discount levels relate to Furniture profitability?
6. Where should management focus to improve business performance?
7. How can business performance be communicated through interactive dashboards?

## 3. Dataset Overview

The dataset contains retail order information, including customer details, products, categories, shipping information, sales, quantities, discounts, and profits.

| Dataset Information | Value |
|---|---:|
| Total Records | 10,194 |
| Distinct Customers | 5,111 |
| Distinct Products | 804 |
| Total Columns | 21 |
| First Order Date | 2023-01-03 |
| Last Order Date | 2026-12-30 |

### Main Dataset Columns

- Order ID and Row ID
- Order Date and Ship Date
- Customer ID and Customer Name
- Segment
- Country, City, State, and Region
- Product ID and Product Name
- Category and Subcategory
- Sales
- Quantity
- Discount
- Profit

## 4. Data Preparation and Quality Checks

Data preparation and validation were performed using SQL Server.

The process included:

- Creating a staging table: `dbo.stg_superstore_orders`.
- Creating a cleaned table: `dbo.clean_superstore_orders`.
- Checking missing values in important fields.
- Validating sales and quantity values.
- Checking discount values against the expected 0–1 range.
- Reviewing order dates and shipping dates.
- Identifying duplicate records.

Four exact duplicate rows (two duplicate pairs) were identified and retained by project decision. They were disclosed rather than silently removed.

**Date limitation:** The source dataset contains records through December 30, 2026. A consistent reporting cutoff should be applied when presenting time-based results, especially for future-dated records.

## 5. SQL Server Analysis

**Tools:** Microsoft SQL Server and SQL Server Management Studio (SSMS).

SQL was used to validate the dataset, perform business analysis, calculate KPIs, and create analytical views.

### SQL Techniques Used

- SELECT, WHERE, ORDER BY
- GROUP BY and HAVING
- Aggregate functions
- INNER JOIN and LEFT JOIN
- Subqueries and correlated subqueries
- CASE statements
- Common Table Expressions (CTEs)
- Window functions
- Ranking functions
- Data validation and duplicate checks
- Analytical views

### Analytical SQL Views

| SQL View | Purpose |
|---|---|
| `vw_monthly_regional_category_performance` | Monthly sales, profit, margin, and performance by region and category |
| `vw_subcategory_performance` | Sales, profit, discounts, and profitability by subcategory |
| `vw_furniture_discount_profitability` | Analysis of discount levels and profitability for Furniture Tables and Bookcases |

### SQL Scripts

- [Monthly Regional Analysis](./Superstore_SQL_Scripts_vw_monthly_region.sql)
- [Subcategory Performance Analysis](./Superstore_SQL_Scripts_vw_subcategory_performance.sql)
- [Furniture Discount Profitability Analysis](./Superstore_SQL_Scripts_vw_furniture_profbility.sql)

## 6. Microsoft Excel Analysis

Excel was used to perform additional calculations, summarize business performance, and create an Executive Dashboard.

### Excel Techniques and Functions

- SUM, AVERAGE, MAX, and MIN
- IF
- SUMIFS
- COUNTIFS
- XLOOKUP
- Conditional calculations
- Percentage formatting
- PivotTables
- PivotCharts
- Interactive Slicers
- Conditional Formatting

### PivotTable Analysis

Three main analytical PivotTables were created:

1. Regional Sales and Profit Analysis.
2. Category Sales and Profit Analysis.
3. Subcategory Sales, Profit, and Profit Margin Analysis.

### Excel Executive Dashboard

The Executive Dashboard contains four KPIs:

| KPI | Result |
|---|---:|
| Total Sales | 2,326,534.35 |
| Total Profit | 292,296.81 |
| Profit Margin | 12.56% |
| Total Records | 10,194 |

### Excel Charts

- Sales and Profit by Region
- Sales and Profit by Category
- Profit Margin by Subcategory

### Interactive Analysis

Two slicers were created:

- Region
- Category

Both slicers are connected to all three PivotTables and their charts, allowing the user to explore performance across different business dimensions.

The KPI cards intentionally display overall dataset totals and remain unchanged when the slicers are applied.

### Excel Deliverables

- [Excel Workbook PDF Export](./Excel%20WorkBook.pdf)
- [Executive Dashboard PDF](./Excutive%20Dashboard.pdf)

The repository currently contains PDF exports. The interactive Excel `.xlsx` workbook should also be uploaded separately to provide visitors with access to the original PivotTables and slicers.

## 7. Power BI Dashboard

**Tool:** Microsoft Power BI Desktop.

The final Power BI report is consolidated into one PBIX file containing two report pages.

### Page 1 — Executive Overview

Displays the three main business KPIs:

- Total Sales
- Total Profit
- Profit Margin

### Page 2 — Sales & Profit Analysis

Includes:

- Monthly Sales Trend
- Sales by Region
- Sales and Profit by Category
- Profit by Subcategory
- Discount versus Profit Margin by Category
- Furniture Discount versus Profit Margin

### Power BI Deliverable

[Download Power BI Report](./Superstore_Sales_Profit_Analysis1final.pbix)

## 8. Key Business Findings

### Overall Performance

| KPI | Result |
|---|---:|
| Total Sales | 2,326,534.35 |
| Total Profit | 292,296.81 |
| Overall Profit Margin | 12.56% |

### Category Performance

| Category | Sales | Profit Margin |
|---|---:|---:|
| Furniture | 754,747.76 | 2.61% |
| Office Supplies | 731,893.31 | 17.22% |
| Technology | 839,893.28 | 17.45% |

**Finding:** Technology generated the highest sales and profit margin among the three categories. Furniture generated substantial sales but had a significantly lower profit margin.

### Regional Performance

| Region | Sales | Profit | Profit Margin |
|---|---:|---:|---:|
| West | 739,813.61 | 110,798.82 | 14.98% |
| East | 691,828.17 | 94,883.26 | 13.71% |
| South | 391,721.91 | 46,749.43 | 11.93% |
| Central | 503,170.67 | 39,865.31 | 7.92% |

**Finding:** West was the strongest region in sales and profit, while Central had the weakest profit margin.

### Subcategory Performance

The analysis identified several important profitability issues:

- Tables generated a negative profit margin of approximately -8.53%.
- Bookcases generated a negative profit margin of approximately -3.15%.
- Supplies also generated a loss.
- Copiers recorded the highest subcategory profit, approximately 56,093.94, with a profit margin of 37.21%.

### Discount Analysis

The Furniture discount analysis showed an association between higher discount levels and weaker profit margins in the analyzed subcategories.

This is an observed relationship and does not, by itself, establish causation.

## 9. Business Recommendations

Based on the analytical results, the following actions are recommended:

1. **Review Furniture profitability:** Investigate pricing, costs, and discount policies for Tables and Bookcases.
2. **Improve Central region performance:** Examine product mix, discounting, and operating costs to understand its lower profit margin.
3. **Protect profitable categories:** Maintain the profitability of Technology and Office Supplies while exploring sustainable growth.
4. **Review loss-making subcategories:** Investigate the reasons behind losses in Tables, Bookcases, and Supplies.
5. **Control discount decisions:** Evaluate promotions using profit and profit margin, not sales alone.
6. **Improve reporting accuracy:** Apply a consistent reporting cutoff and disclose data-quality limitations.

## 10. Project Deliverables

| Deliverable | Description |
|---|---|
| SQL Scripts | Data validation and analytical SQL queries |
| Power BI PBIX | Consolidated interactive report |
| Excel PDF Exports | Excel analysis and executive dashboard presentations |
| Business Findings DOCX | Written business findings and recommendations |
| Dashboard Screenshot | Visual project reference |

### Supporting Files

- [Business Findings and Recommendations](./Business_Findings_and_Recommendations_Large_Font.docx)
- [Dashboard Screenshot](./screenshot.png)
- [Excel Workbook PDF](./Excel%20WorkBook.pdf)
- [Executive Dashboard PDF](./Excutive%20Dashboard.pdf)

## 11. Skills Demonstrated

- SQL Server and T-SQL
- Data Cleaning and Data Validation
- Data Analysis and Business Intelligence
- Microsoft Excel
- PivotTables and PivotCharts
- Excel Functions and Lookups
- Interactive Slicers
- Power BI Desktop
- DAX and KPI Development
- Data Visualization
- Profitability Analysis
- Discount Analysis
- Business Findings and Recommendations
- Analytical Thinking and Problem Solving

## 12. How to Explore the Project

**SQL Server**
- Review the SQL scripts in this repository.
- The analytical view scripts use the cleaned table `dbo.clean_superstore_orders` as their data source.
- A populated SQL Server database is required to execute the queries.

**Power BI**
- Download the PBIX file.
- Open it using Power BI Desktop.
- Configure the SQL Server data connection if using a different environment.

**Excel**
- Review the Excel workbook and Executive Dashboard PDF exports.
- The interactive `.xlsx` workbook can be uploaded as an additional repository deliverable.

## 13. Project Conclusion

This project demonstrates an end-to-end business analysis workflow, starting from data preparation and validation and progressing through SQL analysis, Excel reporting, and Power BI visualization.

By combining three analytical tools, the project provides a practical view of sales performance, regional differences, category profitability, subcategory losses, and discount-related profitability patterns.

The main business lesson is that high sales do not always translate into high profit. Evaluating profit and profit margin alongside revenue provides a more complete understanding of business performance.

---

## 14. Author

**Maysara Kamal Aboelmagd**

Data Analytics | Business Intelligence

Interested in transforming data into meaningful insights and supporting business decisions through SQL Server, Microsoft Excel, and Power BI.

**Contact & Professional Profiles**

- Email: [mysarakamal2001@gmail.com](mailto:mysarakamal2001@gmail.com)
- LinkedIn: [Maysara Kamal](https://www.linkedin.com/in/maysara-kamal-5101a2221/)
- GitHub: [mysarakamal2001-max](https://github.com/mysarakamal2001-max)
- Portfolio: [My Data Analytics Portfolio](https://mysarakamal2001-max.github.io/)

---

**Thank you for viewing this project.**
