# NovaMart — Retail Supply Chain Analytics

An end-to-end retail analytics project using Python, MySQL, SQL, and Power BI to analyze sales performance, customer behavior, product profitability, inventory health, and supply chain operations.

## Project Overview

NovaMart is a retail analytics portfolio project that simulates a retail business environment using synthetic datasets.

The project demonstrates an end-to-end data analytics workflow, including data generation, database preparation, SQL-based business analysis, and interactive Power BI dashboards.

## Business Objectives

- Analyze revenue, profit, and monthly sales trends.
- Identify top-performing products and categories.
- Understand customer purchasing behavior and repeat purchases.
- Evaluate inventory levels and stock replenishment requirements.
- Analyze shipment performance and product returns.
- Build interactive dashboards to support business decision-making.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Synthetic data generation |
| Pandas | Data handling and preparation |
| MySQL | Relational database management |
| SQL | Data analysis and business queries |
| Power BI | Interactive dashboards and reporting |
| DAX | Measures and KPI calculations |

## Project Structure

```text
novamart-retail-supply-chain-analytics/
│
├── Data_Generator/
│   ├── config.py
│   ├── customers.py
│   ├── generator.py
│   ├── order_details.py
│   ├── orders.py
│   ├── returns.py
│   └── shipments.py
│
├── DataSets/
│   ├── Brands.csv
│   ├── Inventory.csv
│   ├── Products.csv
│   ├── Suppliers.csv
│   └── Warehouses.csv
│
├── Images/
│   ├── Executive_Overview.png
│   ├── Supply_Chain_Operations.png
│   └── Customer_Product_Insights.png
│
├── PowerBI/
│   └── DashBoard.pbix
│
├── SQL/
│   ├── 01_Create_Database.sql
│   ├── 02_Load_Data.sql
│   ├── 03_SQL_Analysis.sql
│   └── 04_NovaMart_Views.sql
│
└── README.md
```

## Data Generation

Python scripts generate synthetic retail data for customers, orders, order details, shipments, and returns.

Supporting datasets include products, brands, suppliers, warehouses, and inventory.

The generated data is designed to support analysis across different aspects of retail operations.

**Note:** All datasets are synthetic and created for educational and portfolio demonstration purposes.

## SQL Analysis

MySQL is used to create the relational database, load datasets, perform business analysis, and create analytical views.

The SQL analysis covers:

- Sales and revenue performance
- Monthly sales trends
- Product and category performance
- Profitability analysis
- Customer purchasing behavior
- Order and shipment analysis
- Product returns
- Inventory health and stock replenishment

## Power BI Dashboards

### 1. Executive Overview

Provides a high-level overview of retail business performance.

Key areas:
- Revenue and profit
- Profit margin
- Order and customer performance
- Monthly sales trends
- Category and product performance
- Return analysis

![Executive Overview](Images/Executive_Overview.png)

### 2. Supply Chain Operations

Focuses on inventory and operational performance.

Key areas:
- Inventory health
- Warehouse inventory
- Stock replenishment
- Stockout records
- Supply chain operations

![Supply Chain Operations](Images/Supply_Chain_Operations.png)

### 3. Customer & Product Insights

Explores customer purchasing behavior and product performance.

Key areas:
- Customer segmentation
- Customer revenue
- Repeat purchasing behavior
- Average order value
- Product performance

![Customer & Product Insights](Images/Customer_Product_Insights.png)

## Business Value

The project demonstrates how raw retail data can be transformed into structured information and interactive reports.

It showcases practical analytical skills relevant to:

- Sales performance monitoring
- Customer analysis
- Product profitability analysis
- Inventory management
- Supply chain reporting
- Business intelligence

## 📊 Key Business Insights

*Analysis based on NovaMart's synthetic dataset covering January 2022 to December 2025, including 50,000 orders, 5,000 customers, 500 products, 40 suppliers and 8 warehouses.*

### 1. Overall Business Performance

- **Total Revenue:** ₹658.55 crore
- **Total Gross Profit:** ₹193.43 crore
- **Overall Gross Profit Margin:** 29.37%
- **Total Orders:** 50,000
- **Average Order Value (AOV):** ₹1,31,709.24

### 2. Sales Trends & Time Analysis

- January 2023 recorded the highest monthly revenue at approximately **₹15.44 crore**.
- October 2023 recorded the highest monthly gross profit at approximately **₹4.52 crore**.
- February 2023 recorded the lowest monthly revenue and gross profit.
- Monthly and daily sales analysis was used to identify revenue patterns and high-performing periods.
- Advanced time-series analysis included month-on-month growth, cumulative revenue, cumulative gross profit and a three-month moving average.

### 3. Category Performance

- **Electronics** was the highest revenue-generating category, contributing approximately **₹179.30 crore**.
- The top four categories — Electronics, Home Appliances, Sports & Fitness, and Furniture — contributed approximately **83.67% of total revenue**.
- **Automotive** recorded the highest category gross profit margin at **31.38%**.
- **Furniture** recorded the lowest category gross profit margin at **26.94%**.
- Category-level analysis helped compare revenue contribution and profitability across the product portfolio.

### 4. Product Performance

- **Keyboard 416** was the highest revenue-generating product, with approximately **₹12.01 crore** in sales.
- Keyboard 416 also generated the highest gross profit, approximately **₹4.21 crore**.
- **Hand Sanitizer 397** recorded a gross profit margin of approximately **44.84%**, demonstrating that high-margin products are not necessarily the highest-revenue products.
- Pareto analysis showed that approximately **103 products generated 79.85% of total revenue**.
- Product analysis covered best-selling and worst-selling products, sales quantity, gross profit, profit margins and category-level rankings.

### 5. Customer Analysis

- The top 20% of customers contributed approximately **35.19% of total revenue**.
- **Farhan Dara** was the highest-revenue customer, generating approximately **₹49.02 lakh** in revenue.
- Farhan Dara also generated approximately **₹16.39 lakh** in gross profit.
- Customer analysis included purchase frequency, average order value, repeat purchasing, customer revenue ranking and revenue contribution.
- Customer revenue concentration analysis helped identify high-value customers and understand their contribution to overall business revenue.

### 6. Inventory & Warehouse Analysis

- **Total Inventory:** 1,009,092 units
- **Estimated Inventory Value:** ₹150.47 crore
- **Low-Stock Inventory Records:** 375
- **Out-of-Stock Inventory Records:** 5
- **Overstocked Inventory Records:** 2,822 (based on stock being at least three times the reorder level).
- **Mumbai West Warehouse** held the highest inventory value, approximately **₹20.09 crore**.
- Inventory analysis covered stock availability, reorder levels, inventory value, warehouse distribution and inventory risk classification.

### 7. Returns Analysis

- **Total Return Records:** 6,883
- **Total Refund Amount:** Approximately ₹30.18 crore
- **Orders with at Least One Return:** 6,436
- **Order-Based Return Rate:** 12.87%

**Most Frequent Return Reasons:**

| Return Reason | Number of Returns |
|---|---:|
| Wrong Product | 1,788 |
| Damaged Product | 1,724 |
| Changed Mind | 1,699 |
| Late Delivery | 1,672 |

- Wrong Product was the most frequent return reason.
- Return analysis covered return reasons, product-level returns, category-level performance, customer return patterns and monthly trends.
- These findings can help identify opportunities to improve order accuracy, product quality and delivery operations.

### 8. Supplier Performance

- NovaMart's dataset contains **40 suppliers**.
- **Premium Lifestyle Brands** generated the highest supplier revenue, approximately **₹48.45 crore**.
- Premium Lifestyle Brands contributed approximately **7.36% of total company revenue**.
- **Active Sports India** recorded the highest supplier gross profit margin at **39.02%**.
- Supplier analysis covered products supplied, revenue, gross profit, profit margins, revenue contribution and category-level performance.
- Supplier performance classification helped compare suppliers based on revenue and profitability.

### 9. Advanced SQL & Business Analysis

Advanced SQL techniques were used to analyse business performance and identify trends:

- **Window Functions:** RANK(), DENSE_RANK(), ROW_NUMBER() and LAG().
- **CTEs:** Structured multi-step queries for complex business analysis.
- **Running Totals:** Cumulative revenue and gross profit calculations.
- **Moving Averages:** Three-month moving average of monthly revenue.
- **Growth Analysis:** Month-on-month revenue and gross profit comparisons.
- **Pareto Analysis:** Product revenue contribution and cumulative revenue.
- **Customer Concentration:** Revenue contribution from top-performing customers.
- **Performance Comparison:** Identification of periods where revenue growth and profitability moved in different directions.

**Key Finding:** The monthly analysis identified 12 months where revenue increased while gross profit margin declined. This highlights the importance of monitoring profitability alongside revenue growth.

### 10. Business Recommendations

Based on the analysis, the following areas deserve management attention:

1. **Product Strategy:** Focus on high-revenue products while exploring opportunities to scale high-margin products.
2. **Category Management:** Monitor the profitability of categories with lower gross margins.
3. **Inventory Optimisation:** Review low-stock and overstocked items to improve stock availability and inventory efficiency.
4. **Returns Reduction:** Investigate wrong-product and damaged-product returns to improve fulfilment accuracy and product quality.
5. **Customer Retention:** Develop targeted retention strategies for high-value customers and encourage repeat purchases.
6. **Supplier Management:** Monitor supplier revenue contribution and gross profit margins to support better sourcing decisions.
7. **Profitability Monitoring:** Track gross profit margin alongside revenue to identify growth that may be reducing profitability.

### Project Note

This project uses a **synthetically generated dataset** created for portfolio development and analytical practice. All business findings are derived from this dataset and do not represent the actual performance of a real company.

Gross profit is calculated as sales revenue minus product cost, before operating expenses. It should not be interpreted as net profit.

## How to Explore the Project

1. Review the Python scripts in `Data_Generator/`.
2. Explore the supporting datasets in `DataSets/`.
3. Review the database creation, loading, analysis, and views scripts in `SQL/`.
4. Open `PowerBI/DashBoard.pbix` using Power BI Desktop.
5. Explore the three dashboard pages and their interactive filters.

Database configuration and data source settings may need to be adjusted when running the project on another computer.

## Disclaimer

NovaMart is an independent portfolio project using synthetic data. It is not affiliated with any real retail business.

---

**Project:** NovaMart — Retail Supply Chain Analytics
**Tools:** Python | Pandas | MySQL | SQL | Power BI | DAX