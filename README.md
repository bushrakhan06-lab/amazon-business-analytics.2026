# amazon-business-analytics.2026
🛒 Amazon India – Comprehensive E-Commerce Business Analytics Dashboard (2026)

Topic : Amazon India Ecommerce Business Analytics for Smarter Decisions and Strategic Growth.
An End-to-End Business Intelligence & Data Analytics Project using Microsoft Power BI.


📌 1. Project Overview :

This project presents an end-to-end Business Intelligence solution for comprehensive performance analysis of Amazon India's e-commerce and online retail business.

Developed using Microsoft Power BI, the solution transforms raw business data into meaningful insights through an interactive, multi-dimensional dashboard.

The project covers Six major analytical dimensions:
1. Executive Business Overview.
2. Sales & Revenue Analysis.
3. Profit & Financial Analysis.
4. Inventory & Product Analysis.
5. Customer Analytics.
6. Business Insights & Recommendations.

The primary goal is to identify business problems, monitor performance, discover growth opportunities and support smarter, data-driven decision-making.

🎯 2. Project Objectives
Businesses generate large amounts of data but often struggle to convert it into actionable information.
The project aims to answer important business questions:

- How is the overall business performing?
- Which products and categories generate the highest revenue?
- Which brands and products contribute most to profitability?
- Are business sales targets being achieved?
- Which geographical regions and sales channels drive growth?
- What is the customer retention and repeat purchase performance?
- Which products face inventory and stock-related risks?
- How efficiently are orders being delivered?
- What strategic actions can management take to improve business performance?

It is Designed to support data-driven decision-making and solve business challenges across diverse industries including small and large businesses, retail and e-commerce, restaurants and cafés, manufacturing, wholesale, marketing, budgeting and finance, and many more.


📊 3. Project at a Glance :

Project Title| Amazon India Ecommerce Business Analytics for Smarter Decisions and Strategic Growth
Case Study| Amazon India E-Commerce Business
Domain| Business Intelligence & Data Analytics
Dataset Source| Kaggle
Dataset Type| Secondary / Publicly Available Sample Dataset
Dataset Records| 1,000 Rows
Dataset Columns| 44 Columns
Dashboard Pages| 6
Data Model| Star Schema
Total Model Tables| 6
Dimension Tables| 5
DAX Measures| 50
Primary Tool| Microsoft Power BI

🗂️ 4. Dataset Information :

Dataset Name: Amazon India Sales Data 2026 

Source: Kaggle 
Dataset: [Amazon Sales Data 2026.xlsm](https://github.com/user-attachments/files/35552408/Amazon.Sales.Data.2026.xlsm)

Format: Excel

Dataset Size: 1,000 records × 44 columns

Stated Date Coverage: 1 January 2026 – 31 December 2026

Dataset Categories: The dataset contains business information across.

- Order Information
- Customer Information
- Geographic Information
- Product & Category Information
- Sales Channel & Device Information
- Revenue & Discount Information
- Cost & Profitability Information
- Delivery & Return Information
- Customer Rating Information
- Inventory & Stock Information

The 44 original dataset columns include Order ID, Order Date,	Month	,Quarter,	Year, Customer ID,	Customer Name,	Customer Segment, Country	,State,	City,	Region,	Sales Channel, Device Type,	Category	,Sub-Category	,Product Name,	Brand,	SKU,	Fulfillment Type,	Payment Method	,Order Status,	Quantity,	Unit Price,	Discount %,	Discount Amount, 	Gross Sales,	Net Sales,	Shipping Cost,	COGS	, Profit,	Profit Margin %	, Delivery Days, 	Delivery Status,	Return Status,	Return Reason,	Customer Rating,	Review Count,	Prime Member,	Promotion Type,	Sales Target,	Target Achievement %,	Inventory Level,	Stock Status.

🛠️ 5. Tools & Technologies Used :

•Kaggle: Dataset sourcing.

•Microsoft Excel: Initial data exploration and understanding.

•Microsoft Power BI Desktop: Interactive dashboard development.

•Power Query Editor: Data transformation and cleaning.

•ETL: Extract, Transform and Load.

•DAX (Data Analysis Expressions): Business calculations and analytical measures.

•Power BI Data Modelling: Star schema architecture.

•GitHub: Project documentation and portfolio hosting.

🔄 6. Project Workflow & Methodology:

Phase 1 – Data Collection & Understanding.

- Identified and downloaded the relevant e-commerce dataset from Kaggle.
- Explored the original Excel workbook. Understanding of the Data.
- Studied the 44 dataset columns and their business meanings.
- Identified the available data attributes and analytical requirements.
- Understand the structured and unstructured data in the dataset.
- Defined the major business questions.

Phase 2 – Data Cleaning & ETL :
Used Power Query Editor to prepare the dataset:

- Imported the Excel table into Power BI.
- Renamed and organized the queries.
- Created necessary column. Standardized the columns.
- Reviewed and corrected data types.
- Handled missing values in return reason column.
- Retained missing Customer Rating values.
- Applied Trim and Clean transformations to text columns.
- Used Column Quality, Column Distribution and Column Profile to inspect data quality, errors and column distribution values.
- Loaded the transformed data into the Power BI model.

Phase 3 – Data Modelling: Building Professional Star Schema Data Model.
Designed a six-table star schema.

Fact Table:
- Amazon Data.

Dimension Tables:
1. DimDate – Calendar and time analysis.
2. DimCustomer – Customer identification.
3. DimProduct – Product and category analysis.
4. DimGeography – Regional and geographical analysis.
5. DimChannel – Sales channel and device analysis.

Organize and Clean the Model View, to make model look professional.

Validate The Data Model.

Data modelling relationship establish:
Established five active one-to-many relationships between the fact and dimension tables, using single-direction filtering.

Phase 4 – DAX Measures Development:
Created a dedicated DAX Measure Table containing 50 business and analytical measures.

The measures are organized into eight display folders:
01| Business KPIs| 7
02| Sales & Revenue| 9
03| Profitability| 6
04| Operations| 5
05| Customer Analytics| 7
06| Inventory| 7
07| Time Intelligence| 6
08| Business Insights| 3
 Total| 50

The calculations include:

- Sales and revenue KPIs.
- Profit and profitability metrics.
- Sales target achievement.
- Order status, cancellation and delivery rates.
- Return and customer retention analysis.
- Inventory risk monitoring.
- Month-on-month performance.
- Year-to-date calculations.
- Dynamic text-based DAX measures to communicate business performance insights.

Organise your DAX Measures professionally, for that I use Display Folders.

Format the DAX measures to ensures that revenue/currency, profit, percentages, decimal, text and counts display correctly.

Phase 5 – Interactive Dashboard Development :
Developed six interconnected Power BI dashboard pages using a consistent design system, interactive slicers, KPI cards, charts, tables and analytical visuals

📈 7. Dashboard Pages & Analytical Modules :

01. Executive Overview.
Purpose: Provide management with a complete overview of business health.

Key KPIs:
- Total Sales
- Total Profit
- Target Achievement
- Total Orders
- Unique Customers
- Average Order Value
- Delivery Rate
- Cancellation Rate

Visualizations:
- Monthly Sales Performance.
- Profit Contribution by Category.
- Top 10 Products by Revenue.
- Order Fulfilment & Delivery Performance.
- Executive Insights.

02. Sales & Revenue Analysis.
Purpose: Understand revenue generation, sales growth and target performance.

Key KPIs:
- Total Sales
- Gross Sales
- Total Orders
- Average Order Value
- Total Discount
- Sales Target
- Target Achievement
- Month-on-Month Sales Growth

Visualizations:
- Monthly Sales Trend.
- Sales Performance across India.
- Revenue vs Discount Contribution by Category.
- Sales Channel Performance.
- Sales Target Achievement Table.
- Sales Performance Insights.

03. Profit & Financial Analysis.
Purpose: Evaluate financial health, profitability and cost structure.

Key KPIs:
- Total Profit
- Profit Margin
- Net Sales
- Profit per Delivered Order
- Delivered COGS
- Delivered Shipping Cost
- Loss-Making Orders
- Month-on-Month Profit Growth

Visualizations:
- Monthly Profit Trend.
- Profit Contribution by Brand.
- Top 10 Products by Profit.
- Financial Analysis Table.
- Financial Performance Insights.

04. Inventory & Products Analysis.
Purpose: Monitor stock availability, product demand and inventory risks.

Key KPIs:
- Total Products
- In Stock SKUs
- Low Stock SKUs
- Out of Stock SKUs
- Recorded Inventory Units
- Low Stock Percentage
- Out of Stock Percentage
- Total Quantity Sold

Visualizations:
- Inventory Stock Status.
- Inventory Units by Category.
- Product Demand Analysis.
- Revenue vs Profit Contribution by Product.
- Product Performance Matrix.

05. Customer Analysis.
Purpose: Understand purchasing behaviour, customer retention and customer satisfaction.

Key KPIs:
- Unique Customers
- Delivered Customers
- Repeat Customers
- Repeat Customer Rate
- Average Customer Rating
- Prime Orders
- Prime Order Share
- Return Rate

Visualizations:
- Customer Segment Distribution.
- Revenue Contribution by Customer Segment.
- Prime vs Non-Prime Performance.
- Customer Satisfaction & Rating Analysis.
- Repeat Customer Analysis.

06. Business Insights & Recommendations.
Purpose: Convert analytical findings into management insights and strategic actions.

Visualizations:
- Business Performance Overview.
- Business Risk & Performance Monitoring.
- Risk Trend Analysis.
- Product Growth Opportunity Matrix.
- Management Scorecard.
- Order Fulfilment Status.

🧠 8. Business Intelligence & Analytical Capabilities.

The dashboard enables management to explore:
•Multi-dimensional business performance analysis.
•Interactive filtering and cross-page exploration.
•Time intelligence and monthly performance comparisons.
•Sales target and profitability monitoring.
•Product and inventory risk identification.
•Customer retention and purchasing behaviour analysis.
•Dynamic business commentary.
•Management-oriented insights and recommendations.

Project Deliverables: 
•Interactive six-page Power BI dashboard.
•Six-table star schema data model.
•Dedicated DAX Measure Table with 50 measures.
•Power Query ETL workflow.
•Business performance and operational KPIs.
•Business insights and strategic recommendations.
•Project documentation and dashboard screenshots.

📷 9. Dashboard Preview.

01. Executive Overview :

<img width="1237" height="672" alt="01  Executive_Overview" src="https://github.com/user-attachments/assets/3243b2d0-48d6-4a4c-8ff0-c3cc037a57a8" />

02. Sales & Revenue Analysis :

<img width="1321" height="741" alt="02  Sales_ _Revenue_Analysis" src="https://github.com/user-attachments/assets/2b24d288-deb2-49b3-b424-25690dcf6778" />

03. Profit & Financial Analysis :

<img width="1339" height="751" alt="03  Profit_ _Financial_Analysis" src="https://github.com/user-attachments/assets/d1cdb970-432b-4284-8d06-5acc7ce83caf" />

04. Inventory & Products Analysis :

<img width="1336" height="753" alt="04  Inventory_ _Product_Analysis" src="https://github.com/user-attachments/assets/81ce216f-8ce3-4801-9098-175dba4cf59e" />

05. Customer Analysis :

<img width="1333" height="750" alt="05  Customer_Analysis" src="https://github.com/user-attachments/assets/25aecfcb-37cf-44af-a67b-9645c3ce10d2" />

06. Business Insights & Recommendations :

<img width="1342" height="754" alt="06  Business_Insights_ _Recommendations" src="https://github.com/user-attachments/assets/7ac45b20-0c38-4fc7-8074-ca20ec2f29f1" />

07. Star Schema Data Model :

<img width="1600" height="679" alt="07  Star_Schema_Data_Model" src="https://github.com/user-attachments/assets/03467177-88ec-47f6-8394-e2a807ac7498" />

🎓 10. Skills Demonstrated.

Technical Skills:
- Microsoft Power BI
- Power Query
- DAX
- Microsoft Excel
- ETL
- Data Cleaning
- Data Transformation
- Data Modelling
- Star Schema Architecture
- Data Visualization
- KPI Development

Business & Analytical Skills:

- Business Intelligence
- Business Requirements Analysis
- Sales & Revenue Analysis
- Profitability Analysis
- Customer Analytics
- Inventory Analysis
- Performance Monitoring
- Business Insights
- Strategic Recommendations
- Data-Driven Decision-Making

📥 10. Download the Power BI Dashboard

The interactive Power BI dashboard developed for this project is available below.

Dashboard File: https://github.com/bushrakhan06-lab/amazon-business-analytics.2026/releases/tag/v1.0

Version: v1.0

The dashboard contains two analytical pages:
Executive Overview – Overall business performance and KPIs.
Sales Performance Analysis – Revenue, orders and sales trends.
Product Performance Analysis – Product categories and top-performing products.
Customer Insights – Customer behaviour and purchasing patterns.
Profitability Analysis – Profit margins, revenue and financial performance.
Inventory Analysis – Stock levels and inventory performance.

🚀 11. Future Scope:

Potential future enhancements include:
- Integration of larger and more comprehensive business datasets.
- Automated data refresh and reporting.
- Advanced customer segmentation.
- Sales forecasting.
- Predictive inventory analytics.
- Demand forecasting.
- Advanced business performance monitoring.

GitHub Repository: https://github.com/bushrakhan06-lab/amazon-business-analytics.2026

Author:

Bushra Khan

Bachelor of Computer Applications Student

Business Intelligence | Data Analytics | Power BI

This project is part of my learning journey in Data Analytics.

---

⚠️ Disclaimer

This is an independent academic and portfolio project developed for educational and analytical purposes using a publicly available Kaggle dataset.

It is not an official Amazon project and is not affiliated with, endorsed by or commissioned by Amazon.


Amazon is a trademark of Amazon.com, Inc. All rights belong to their respective owners.
