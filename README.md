# Retail Sales & Customer Analysis

## Project Overview

An end-to-end data analytics project focused on analyzing retail sales performance, customer purchasing behavior, product performance, and geographical revenue distribution using Microsoft Excel, MySQL, and Power BI.

## Project Objectives

- Clean and transform raw transactional data.
- Analyze sales trends and business performance.
- Identify top-performing products and countries.
- Evaluate customer retention and purchasing behavior.
- Segment customers based on revenue contribution.
- Develop interactive dashboards to communicate business insights.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning and exploratory analysis |
| Power Query | Data transformation and preparation |
| MySQL | SQL-based analysis and KPI calculations |
| Power BI | Interactive dashboards and data visualization |
| DAX | Calculated measures and customer segmentation |
| GitHub | Project documentation and version control |

## Dataset

- **Source:** UCI Machine Learning Repository – Online Retail
- **Period:** December 2010 – December 2011
- **Cleaned Records:** 397,884
- **Industry:** Online Retail

[Original Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)

### Dataset Attribution & License

- **Creator:** Daqing Chen
- **Institution:** London South Bank University
- **Source:** UCI Machine Learning Repository
- **DOI:** https://doi.org/10.24432/C5BW33
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

The original dataset was cleaned, transformed, and analyzed for educational and portfolio purposes. Credit for the original dataset belongs to its creator.


## Data Cleaning & Preparation

- Removed cancelled transactions.
- Filtered invalid quantities and unit prices.
- Checked missing values.
- Removed duplicate records.
- Created calculated sales amount and date-related fields.
- Validated record counts and total revenue across analytical tools.

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Revenue | £8,911,407.90 |
| Total Transactions (Line Items) | 397,884 |
| Total Orders | 18,532 |
| Total Customers | 4,338 |
| Average Order Value | £480.87 |
| Repeat Customers | 2,845 |
| Repeat Customer Rate | 65.58% |

## Power BI Dashboard

The interactive report consists of three analytical pages:

### 1. Sales Overview

- Revenue and order KPIs
- Monthly sales trends
- Monthly order trends
- Country and month filters

### 2. Customer Analysis

- Customer retention metrics
- Top 10 customers by revenue
- Customer segmentation
- Revenue contribution by customer segment

### 3. Product & Country Analysis

- Top 10 products by revenue
- Top 10 products by quantity sold
- Top 10 countries by revenue

## Dashboard Screenshots

### Sales Overview

![Sales Overview](sales-overview.png)

### Customer Analysis

![Customer Analysis](customer-analysis.png)

### Product & Country Analysis

![Product and Country Analysis](product-country-analysis.png)




## Key Business Insights

- The United Kingdom contributed approximately 82% of total revenue.
- November 2011 recorded the highest monthly revenue, exceeding £1.16 million.
- Approximately 65.58% of customers placed multiple orders.
- High-value customers generated approximately 54% of total revenue.
- PAPER CRAFT, LITTLE BIRDIE was the highest-revenue product among the selected merchandise records.
- December 2011 represents a partial month and should not be directly compared with complete months.

## Business Recommendations

- Develop targeted retention strategies for repeat customers.
- Introduce loyalty initiatives for high-value customer segments.
- Prepare inventory and marketing campaigns for peak sales periods.
- Explore opportunities to diversify revenue across international markets.

## Repository Structure

- `Online Retail workbook.xlsx` – Excel data analysis
- `retail_cleaned.csv` – Cleaned transactional dataset
- `retail_sales_analysis.sql` – MySQL analytical queries
- `Retail Sales and Customer Analysis.pbix` – Interactive Power BI report
- `README.md` – Project documentation

## Skills Demonstrated

Data Cleaning · Exploratory Data Analysis · SQL · Power Query · DAX · Data Visualization · Customer Segmentation · Business Intelligence · Dashboard Development · Analytical Thinking

## Conclusion

This project demonstrates an end-to-end analytical workflow, from raw data preparation and SQL-based analysis to interactive business intelligence reporting. The findings provide actionable insights into sales performance, customer retention, and revenue growth opportunities.

## Author

**Chamodi Umayangana**

Aspiring Data Analyst | IT Undergraduate# retail-sales-customer-analysis
End-to-end retail sales and customer analysis using Excel, MySQL, and Power BI.
