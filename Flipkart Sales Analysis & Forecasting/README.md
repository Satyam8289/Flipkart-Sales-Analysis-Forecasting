# Flipkart Sales Analysis & Forecasting

## Overview
This repository contains a comprehensive analysis of Flipkart sales data to derive actionable insights and forecast key business metrics. The project aims to understand customer behavior, product performance, revenue patterns, delivery efficiency, and returns. Forecasting models are applied to predict future trends and support business planning.

## Project Scope
- Analyze customer, product, and order data.
- Evaluate revenue performance and losses (returns, cancellations).
- Forecast future sales and customer trends using time-series models.
- Visualize insights in an interactive Power BI dashboard.

## Objectives
- Identify top-performing products and categories.
- Understand customer demographics and buying patterns.
- Monitor delivery and return efficiency.
- Forecast revenue, orders, and customer growth.
- Provide data-driven recommendations for operational improvement.

## Data Layer
The project uses the following datasets:
- **Customers:** Customer demographics, registration details, gender, location.
- **Orders:** Order IDs, order dates, customer IDs, payment info.
- **Order Items:** Product IDs, quantity, price, discounts.
- **Products:** Product categories, pricing, ratings.
- **Delivery:** Shipment dates, delivery status, logistics info.
- **Returns:** Return reason, date, refund amount.

## Analytics
### Key Metrics
- Revenue Metrics: Gross vs Net revenue, total sales per month/year.
- Customer Metrics: New vs returning customers, gender-wise distribution.
- Product Metrics: Top-selling products, category performance, return rates.
- Delivery Metrics: On-time delivery percentage, average delivery time.
- Return & Leakage Metrics: Revenue lost due to returns/cancellations.

### Tools & Techniques
- SQL joins (INNER, LEFT) to combine datasets.
- Aggregations, window functions, and subqueries.
- Python (Pandas) for data cleaning, manipulation, and metric computation.
- Analysis of gross vs net revenue to identify revenue leakage.

## Forecasting
- **Model Used:** Prophet (Python) for time-series forecasting.
- **Forecasted Metrics:** Customer growth, product demand, number of orders, revenue trends.
- **Insights:** Seasonal trends identified; peak revenue months and high-demand products predicted for inventory and marketing planning.

## Power BI Dashboard
- **Components:** KPI Cards, Revenue Analysis, Category Analysis, Customer Segmentation, Order & Delivery Trends.
- **Insights:** Higher return rates in certain categories, peak sales months identified, gender-wise buying patterns, delayed delivery correlation with returns.
- *Power BI screenshots included in /PowerBI or /Docs.*

## Recommendations
- Optimize inventory for peak-demand months.
- Implement targeted marketing for high-value customer segments.
- Address delivery delays in regions with high return rates.
- Monitor high-return product categories to reduce revenue leakage.
- Use forecasts to plan stock, promotions, and staffing.

## Technical Stack & Skills
- **SQL:** Joins, aggregations, window functions, subqueries.
- **Python:** Pandas, Prophet.
- **Power BI:** Dashboard design, KPI cards, slicers, interactive visualizations.
- **Soft Skills:** Analytical thinking, data storytelling, actionable insights.

## Repository Structure
```
Flipkart-Sales-Analysis/
├── README.md
├── Data/
├── SQL/
├── Python/
├── PowerBI/
└── Docs/
```

## How to Use
1. Clone the repository.
2. Use the datasets in /Data to run SQL queries or Python notebooks.
3. Open /PowerBI dashboards for visualization.
4. Refer to /Docs/Flipkart_Sales_Analysis.pdf for project report and insights.

