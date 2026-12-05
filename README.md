# Supply_Chain_and_Inventory_Ops
# Supply Chain & Inventory Operations Analytics

## Project Overview

This project presents an end-to-end supply chain analysis for a beauty and fashion company, focusing on inventory optimization, supplier performance, logistics efficiency and product profitability.

The objective is to transform raw supply chain data into actionable business insights that support operational decision-making, reduce unnecessary expenses and improve inventory planning.

## Business Problem

The operations team faces challenges related to inventory shortages, excess stock, supplier delays, product defects and transportation expenses. This project evaluates these challenges through data-driven analysis and an interactive Power BI dashboard.

## Business Objectives

- Identify SKUs at risk of stock-outs and excessive inventory.
- Optimize inventory planning using safety stock and reorder points.
- Evaluate supplier performance based on lead times and defect rates.
- Identify cost-effective shipping carriers and transportation modes.
- Estimate profitability across product categories.
- Provide actionable recommendations to improve operational efficiency.

## Dataset

**Source:** [Supply Chain Analysis – Kaggle](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis)

- Records: 100 SKUs
- Original attributes: 24
- Industry: Fashion and Beauty
- Product categories: Haircare, Skincare and Cosmetics

The dataset includes product sales, revenue, inventory levels, supplier information, manufacturing costs, quality inspections and transportation details.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas & NumPy | Data cleaning and calculations |
| Matplotlib & Seaborn | Exploratory data visualization |
| Google Colab | Analytical development environment |
| Power BI | Interactive dashboard development |
| DAX | Business metrics and KPI calculations |
| GitHub | Project documentation and version control |

## Key Areas of Analysis

### Inventory Management

- Daily demand estimation
- Days of stock calculation
- Stock-out risk identification
- Overstock classification
- Safety stock calculation
- Reorder point and replenishment prioritization

### Supplier Performance

- Average supplier lead time
- Product defect rate analysis
- Failed inspection rate
- Manufacturing cost comparison
- Weighted supplier performance ranking

### Logistics Optimization

- Shipping carrier cost comparison
- Delivery time analysis
- Transportation mode evaluation
- Route performance analysis
- Shipping cost versus delivery time comparison

### Product Profitability

- Revenue by product category
- Manufacturing expense estimation
- Shipping expense analysis
- Estimated profit and profit margin

## Power BI Dashboard

The interactive dashboard provides a consolidated view of supply chain performance through:

- Total Revenue
- Average Supplier Lead Time
- Average Defect Rate
- Stock-out Risk SKUs
- Inventory Health Distribution
- Supplier Performance Scorecard
- Shipping Cost vs. Delivery Time
- Product Profitability Analysis
- Inventory Reorder Priority Table
- Interactive Product Category Filters

## Business Recommendations

**Inventory Optimization:** Prioritize replenishment for SKUs with insufficient stock coverage and review purchasing quantities for overstocked products.

**Supplier Management:** Review suppliers with high defect rates and extended lead times to improve product quality and delivery reliability.

**Logistics Efficiency:** Evaluate shipping carriers, transportation modes and routes that provide a better balance between delivery speed and operational costs.

## Assumptions & Limitations

- Product sales are assumed to represent a 30-day period.
- Safety stock is calculated using a five-day demand buffer.
- Stock coverage exceeding three times replenishment lead time is classified as potential overstock.
- The two lead-time columns are interpreted as replenishment and supplier lead times.
- Manufacturing costs are assumed to represent per-unit expenses.
- Shipping costs are assumed to represent expenses per SKU record.
- Estimated profitability is scenario-based and does not represent confirmed accounting profit.
- The limited dataset size restricts the generalizability of the findings.

## Conclusion

This project demonstrates how data analytics and business intelligence can support effective supply chain management. By integrating inventory planning, supplier evaluation, logistics analysis and profitability assessment, the project provides a structured approach to identifying operational inefficiencies and supporting informed business decisions.
