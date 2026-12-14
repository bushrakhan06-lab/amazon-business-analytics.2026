DAX Measures Documentation.

Amazon India ECommerce Business Analytics | Power BI

1. Overview :

This document provides the documentation of 50 DAX measures developed for the Amazon India E-Commerce Business Analytics project using Microsoft Power BI.

The measures are organized into eight display folders within a dedicated "DAX Measure Table". They support business performance monitoring, financial analysis, customer analytics, inventory management, operational evaluation and time-based comparisons.

Total DAX Measures: 50
Measure Categories: 8
BI Tool: Microsoft Power BI
Calculation Language: Data Analysis Expressions (DAX)

2. Measure Categories :

Category| Number of Measures
Business KPIs| 7
Sales & Revenue| 9
Profitability| 6
Operations| 5
Customer Analytics| 7
Inventory| 7
Time Intelligence| 6
Business Insights| 3
Total| 50

---

3. Business KPIs.

These measures provide an overview of business activity, order performance and customer reach.

No.| Measure Name| Purpose
1| Total Orders| Calculates the total number of orders.
2| Delivered Orders| Calculates the number of successfully delivered orders.
3| Shipped Orders| Calculates the number of shipped orders.
4| Cancelled Orders| Calculates the number of cancelled orders.
5| Total Quantity Sold| Calculates the total quantity of products sold.
6| Unique Customers| Calculates the distinct number of customers.
7| Delivered Customers| Calculates the distinct number of customers with delivered orders.

4. Sales & Revenue.

These measures evaluate revenue generation, discount impact, average order value and sales target performance.

No.| Measure Name| Purpose
8| Net Sales| Calculates total net sales revenue.
9| Gross Sales| Calculates total gross sales before deductions.
10| Average Order Value| Calculates average sales value per order.
11| Total Discount| Calculates the total discount amount.
12| Average Discount Rate| Calculates the average discount rate.
13| Sales Target| Calculates the total sales target.
14| Target Achievement| Evaluates sales performance against the target.
15| Target Variance| Calculates the difference between actual sales and the target.
16| Target Variance %| Calculates the percentage difference between actual sales and the target.

5. Profitability.

These measures evaluate financial performance, profitability, costs and loss-making transactions.

No.| Measure Name| Purpose
17| Total Profit| Calculates total profit.
18| Profit Margin| Evaluates profit as a percentage of net sales.
19| Delivered COGS| Calculates the cost of goods sold for delivered orders.
20| Delivered Shipping Cost| Calculates shipping costs associated with delivered orders.
21| Loss-Making Orders| Identifies orders with negative profit.
22| Profit per Delivered Order| Calculates average profit per delivered order.

6. Operations.

These measures monitor order fulfilment, delivery efficiency and product returns.

No.| Measure Name| Purpose
23| Cancellation Rate| Calculates the percentage of cancelled orders.
24| Delivery Rate| Calculates the percentage of orders successfully delivered.
25| Average Delivery Days| Calculates the average delivery duration.
26| On-Time Delivered Orders| Calculates the number of orders delivered within the defined delivery threshold.
27| On-Time Delivery Rate| Calculates the percentage of delivered orders completed on time.
28| Return Orders| Calculates the number of returned orders.
29| Return Rate| Calculates the percentage of orders returned.

7. Customer Analytics.

These measures help understand customer engagement, repeat purchasing, membership and satisfaction.

No.| Measure Name| Purpose
30| Average Customer Rating| Calculates the average recorded customer rating.
31| Repeat Customers| Identifies customers who placed multiple orders.
32| Repeat Customer Rate| Calculates the percentage of customers who made repeat purchases.
33| Prime Orders| Calculates the number of orders associated with Prime members.
34| Prime Order Share| Calculates the percentage of orders associated with Prime members.

8. Inventory.

These measures monitor product availability, inventory levels and potential stock-related risks.

No.| Measure Name| Purpose
35| Total Products| Calculates the total number of distinct products.
36| In Stock SKUs| Calculates the number of SKUs currently in stock.
37| Low Stock SKUs| Calculates the number of SKUs with low stock levels.
38| Out of Stock SKUs| Calculates the number of SKUs with no available stock.
39| Recorded Inventory Units| Calculates the recorded inventory quantity.
40| Low Stock Percentage| Calculates the percentage of SKUs classified as low stock.
41| Out of Stock Percentage| Calculates the percentage of SKUs classified as out of stock.

9. Time Intelligence.

These measures support time-based performance comparisons and cumulative financial analysis.

No.| Measure Name| Purpose
42| Previous Month Sales| Retrieves sales for the previous month.
43| Month-on-Month Sales Growth| Evaluates the percentage change in sales compared with the previous month.
44| Year-to-Date Sales| Calculates cumulative sales from the beginning of the year.
45| Year-to-Date Profit| Calculates cumulative profit from the beginning of the year.
46| Previous Month Profit| Retrieves profit for the previous month.
47| Month-on-Month Profit Growth| Evaluates the percentage change in profit compared with the previous month.

10. Business Insights.

These measures generate dynamic analytical messages to support management interpretation and decision-making.

No.| Measure Name| Purpose
48| Executive Commentary| Generates dynamic business performance commentary.
49| Sales Performance Insight| Provides dynamic insights into sales performance.
50| Profitability Insight| Provides dynamic insights into profitability and financial performance.

---

11. DAX Measure Development Approach.

The measures were developed using DAX in Microsoft Power BI.

The development process included:

1. Creating a dedicated DAX Measure Table.
2. Organizing measures into eight display folders.
3. Applying appropriate number formats, including currency, percentages, whole numbers and decimal values.
4. Using measures across dashboard KPI cards, charts, tables and other visualizations.
5. Applying report filter context through slicers and dimension-table relationships.
6. Developing dynamic commentary measures for business insights.

12. Data Model Integration.

The measures operate within a Star Schema data model consisting of:

Fact Table :
- Amazon Data

Dimension Tables :
- DimDate
- DimCustomer
- DimProduct
- DimGeography
- DimChannel

The dimension tables provide analytical filter context for evaluating business performance across different dates, customers, products, geographical locations and sales channels.

13. Important Calculation Considerations :

The interpretation of individual measures depends on their underlying DAX expressions and business definitions.

The following definitions should be verified against the implemented formulas:

- Whether Total Orders counts distinct Order IDs or transaction rows.
- Whether Average Order Value uses all orders or only delivered orders.
- How cancelled, shipped and returned orders are treated in each KPI.
- How repeat customers are identified.
- What delivery threshold defines an on-time order.
- How inventory stock status and SKU counts are evaluated.
- How blank or zero previous-period values are handled in growth calculations.

These definitions are important for maintaining consistency and accuracy across dashboard pages.

Formating the DAX Measures formulas to ensures that the revenue, profit, percentage, decimal and count values are display correctly.

14. Dashboard Applications :

The 50 measures support the following six Power BI dashboard pages:

1. Executive Overview
2. Sales & Revenue Analysis
3. Profit & Financial Analysis
4. Inventory & Products Analysis
5. Customer Analysis
6. Business Insights & Recommendations

15. Conclusion :

The 50 DAX measures form the analytical foundation of this Power BI project. They transform the prepared dataset into measurable business indicators and support interactive analysis across sales, profitability, operations, customers, inventory and strategic business performance.

Project: Amazon India Ecommerce Business Analytics for Smarter Decisions and Strategic Growth
Case Study: Amazon India E-Commerce Business Analytics
Technology: Microsoft Power BI | DAX | Power Query | Star Schema
