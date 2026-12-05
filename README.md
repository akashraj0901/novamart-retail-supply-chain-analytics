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

## Key Business Insights

Analysis of NovaMart's generated retail dataset covering 2022–2025 revealed the following:

### Annual Business Performance
- Annual revenue remained relatively stable at approximately ₹164–166 crore.
- Revenue declined by 0.88% in 2023 and 0.18% in 2024, followed by a modest 0.11% recovery in 2025.
- Gross profit margin remained relatively consistent, between 29.27% and 29.51%.

### Category Performance
- Electronics was the largest revenue-generating category, contributing 27.23% of total revenue.
- Electronics, Home Appliances, Sports & Fitness, and Furniture together accounted for 83.67% of revenue.
- Automotive recorded the highest category gross profit margin at 31.38%.
- Furniture had the lowest category gross profit margin at 26.94%.

### Product Performance
- Nine of the ten highest-revenue products belonged to Electronics.
- Keyboard 416 was the highest-revenue product, generating approximately ₹12.01 crore.
- Wireless Earbuds 57 generated approximately ₹3.78 crore in gross profit, illustrating that revenue rankings and profit rankings can differ.

*Note: All findings are derived from the project's generated dataset. Gross profit is calculated before operating expenses.*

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