Star Schema Data Model Documentation.

1. Overview :

This project uses a Star Schema data model in Microsoft Power BI to organize Amazon India e-commerce sales data for multidimensional business analysis.

The model consists of:

- 1 Fact Table: Amazon Data
- 5 Dimension Tables: DimDate, DimCustomer, DimProduct, DimGeography and DimChannel

The fact table stores transactional business data, while dimension tables provide descriptive attributes for filtering, grouping and analysing business performance.

The model supports reporting across sales, revenue, profitability, customers, products, geography, sales channels and time.

2. Data Model Architecture :

Fact Table :
- "Amazon Data"

Dimension Tables :
1. "DimDate"
2. "DimCustomer"
3. "DimProduct"
4. "DimGeography"
5. "DimChannel"

Each dimension table connects to the central fact table through an active one-to-many (1:*) relationship, using single-direction filtering from the dimension to the fact table.

3. Star Schema Diagram :

The following diagram represents the logical structure of the Power BI data model.

flowchart TB
    Date["DimDate"]
    Customer["DimCustomer"]
    Product["DimProduct"]
    Geography["DimGeography"]
    Channel["DimChannel"]

    Fact[("Amazon Data<br/>FACT TABLE")]

    Date -->|"1 : *"| Fact
    Customer -->|"1 : *"| Fact
    Product -->|"1 : *"| Fact
    Geography -->|"1 : *"| Fact
    Channel -->|"1 : *"| Fact

    classDef fact fill:#DCEBFF,stroke:#2563EB,color:#172554,stroke-width:2px
    classDef dimension fill:#E5F5E9,stroke:#26934A,color:#14532D,stroke-width:1px

    class Fact fact
    class Date,Customer,Product,Geography,Channel dimension

Note: The diagram illustrates the logical table structure and relationship direction.

4. Fact Table – Amazon Data :

Table Name: "Amazon Data"
Table Type: Fact Table

The Amazon Data table is the central table of the model. It contains the transactional and quantitative information used for business calculations and reporting.

Key Information :
Attribute| Details
Table Name| Amazon Data
Table Type| Fact
Source| Kaggle Excel Dataset
Original Records| 1,000
Original Columns| 44
Data Preparation| Power Query Editor
Analytical Purpose| Transaction-level business analysis

Important Columns :
Column| Description
Order ID| Order identification
Order Date| Transaction date
Customer ID| Customer identification
Product Name| Product description
Brand| Product brand
Category| Product category
Sub-Category| Product sub-category
Country| Country information
State| State information
City| City information
Sales Channel| Sales channel
Device Type| Device used for purchasing
Quantity| Units purchased
Gross Sales| Sales before applicable deductions
Net Sales| Sales after applicable deductions
Profit| Profit amount
COGS| Cost of goods sold
Shipping Cost| Shipping expenses
Order Status| Order fulfilment status
Return Status| Return information
Inventory Level| Recorded inventory quantity

The fact table connects with all five dimension tables through their corresponding keys or identifying columns.

5. Dimension Tables :

5.1 DimDate :

Table Name: "DimDate"
Table Type: Dimension

The DimDate table provides calendar attributes for time-based analysis and time intelligence calculations.

Records: 365 calendar dates for 2026.

Primary Key: Date

Column| Description
Date| Unique calendar date
Year| Calendar year
Quarter| Calendar quarter
Month Number| Numeric month
Month Name| Full month name
Month-Year| Month and year combination
Day| Day of the month
Day Name| Name of the weekday
Day Number| Numeric weekday
Week Number| Calendar week number
Weekday/Weekend| Day classification

DAX Formula :

DimDate =
ADDCOLUMNS(
    CALENDAR(
        DATE(2026, 1, 1),
        DATE(2026, 12, 31)
    ),
    "Year", YEAR([Date]),
    "Quarter", "Q" & FORMAT([Date], "Q"),
    "Month Number", MONTH([Date]),
    "Month Name", FORMAT([Date], "MMMM"),
    "Month-Year", FORMAT([Date], "MM-YYYY"),
    "Day", DAY([Date]),
    "Day Name", FORMAT([Date], "DDDD"),
    "Day Number", WEEKDAY([Date], 2),
    "Week Number", WEEKNUM([Date], 2),
    "Week Name",
        IF(
            WEEKDAY([Date], 2) >= 6,
            "Weekend",
            "Weekday"
        )
)

Purpose:
- Monthly and quarterly sales analysis.
- Year-to-date calculations.
- Month-on-month growth analysis.
- Time-based profitability analysis.
- Date filtering across dashboard pages.

The date table was created using DAX "CALENDAR()" for the period 1 January to 31 December 2026. It was marked as the model's date table, and month and day labels were sorted using their corresponding numeric columns.

5.2 DimCustomer :

Table Name: "DimCustomer"
Table Type: Dimension

The DimCustomer table contains distinct customer identifiers for customer-level analysis.

Records: 900 unique Customer IDs.

Primary Key: Customer ID

Column| Description
Customer ID| Unique customer identifier

DAX Formula :

DimCustomer =
DISTINCT(
    SELECTCOLUMNS(
        'Amazon Data',
        "Customer ID",
        'Amazon Data'[Customer ID]
    )
)

Purpose:
- Unique customer analysis.
- Customer-level filtering.
- Repeat customer analysis.
- Customer-related sales calculations.

The dimension was created by extracting distinct Customer IDs from the fact table.

Customer segment and Prime membership attributes remain in the fact table and are analysed using those transaction-level attributes.

5.3 DimProduct :

Table Name: "DimProduct"
Table Type: Dimension

The DimProduct table contains distinct product combinations for product and brand analysis.

Records: 85 distinct product combinations.

Primary Key: ProductKey

Column| Description
ProductKey| Unique product combination key
Product Name| Product description
Brand| Product brand
Category| Product category
Sub-Category| Product sub-category

DAX Formula :

ProductKey =
UPPER(TRIM('Amazon Data'[Product Name]))
& "|" &
UPPER(TRIM('Amazon Data'[Brand]))
& "|" &
UPPER(TRIM('Amazon Data'[Category]))
& "|" &
UPPER(TRIM('Amazon Data'[Sub-Category])
)

DimProduct =
DISTINCT(SELECTCOLUMNS('Amazon Data',
        "ProductKey", 'Amazon Data'[ProductKey],
        "Product Name", 'Amazon Data'[Product Name],
        "Brand", 'Amazon Data'[Brand],
        "Category", 'Amazon Data'[Category],
        "Sub-Category", 'Amazon Data'[Sub-Category])
)

Purpose:
- Product-level sales analysis.
- Brand performance analysis.
- Category and sub-category analysis.
- Product profitability analysis.
- Product demand and inventory analysis.

The ProductKey was constructed using normalized Product Name, Brand, Category and Sub-Category attributes.

5.4 DimGeography :

Table Name: "DimGeography"
Table Type: Dimension

The DimGeography table provides geographical attributes for regional and location-based analysis.

Records: 17 distinct geographical combinations.

Primary Key: GeoKey

Column| Description
GeoKey| Unique geographical combination key
Country| Country name
State| State name
City| City name
Region| Geographical region

DAX Formula :

GeoKey =
UPPER(TRIM('Amazon Data'[Country]))
& "|" &
UPPER(TRIM('Amazon Data'[State]))
& "|" &
UPPER(TRIM('Amazon Data'[City]))

DimGeography =
DISTINCT(SELECTCOLUMNS('Amazon Data',
     "GeoKey", 'Amazon Data'[GeoKey],
     "Country", 'Amazon Data'[Country],
        "State", 'Amazon Data'[State],
        "City", 'Amazon Data'[City],
        "Region", 'Amazon Data'[Region])
)

Purpose:
- State-level sales analysis.
- City-level performance analysis.
- Regional business comparisons.
- Geographical revenue analysis.

The GeoKey was constructed using Country, State and City attributes.

5.5 DimChannel:

Table Name: "DimChannel"
Table Type: Dimension

The DimChannel table provides sales channel and device information for channel-based performance analysis.

Records: 8 distinct channel and device combinations.

Primary Key: ChannelKey

Column| Description
ChannelKey| Unique channel combination key
Sales Channel| Sales channel
Device Type| Purchasing device type

DAX Formula :

ChannelKey =
UPPER(TRIM('Amazon data'[Sales Channel]))
& "|"& 
UPPER(TRIM('Amazon data'[Device Type]))

DimChannel =
DISTINCT(SELECTCOLUMNS('Amazon data',      
        "ChannelKey", 'Amazon data'[ChannelKey],
        "Sales Channel", 'Amazon data'[Sales Channel],
        "Device Type", 'Amazon data'[Device Type])
)

Purpose:
- Sales channel performance analysis.
- Device-based sales comparisons.
- Revenue contribution by channel.
- Channel-level business performance monitoring.

The ChannelKey was constructed using Sales Channel and Device Type attributes.

6. Relationship Configuration :

The model contains five active relationships between the dimension tables and the central fact table.

Dimension Table| Dimension Key| Fact Table Column| Cardinality
DimDate| Date| Order Date| 1:*
DimCustomer| Customer ID| Customer ID| 1:*
DimProduct| ProductKey| ProductKey| 1:*
DimGeography| GeoKey| GeoKey| 1:*
DimChannel| ChannelKey| ChannelKey| 1:*

Relationship Properties :
Property| Configuration
Relationship Type| One-to-Many
Cardinality| 1:*
Cross-Filter Direction| Single
Relationship Status| Active
Filtering Direction| Dimension to Fact

Note: The ProductKey, GeoKey and ChannelKey columns must be present in the fact table as well as their respective dimension tables for these relationships to work.

7. Data Model Design Principles :

The following principles were applied while designing the model:

1. Centralized Fact Table: Transactional information is maintained in one central fact table.
2. Separate Dimensions: Descriptive attributes are organized into dedicated dimension tables.
3. Unique Dimension Keys: Each dimension uses a unique identifying key.
4. One-to-Many Relationships: Each dimension connects to the fact table through a one-to-many relationship.
5. Single-Direction Filtering: Filters flow from dimension tables to the fact table.
6. Dedicated Date Table: A separate calendar table supports consistent time intelligence.
7. Reduced Redundancy: Distinct dimension records help organize descriptive information.

8. Benefits of the Star Schema :

The Star Schema provides several advantages:

- Simplifies the Power BI data model.
- Supports multidimensional business analysis.
- Improves report filtering and navigation.
- Makes DAX calculations easier to organize.
- Separates transactional data from descriptive attributes.
- Supports consistent analysis across dashboard pages.
- Provides a scalable structure for future analytical requirements.

9. Data Model Validation :

The model was reviewed to verify its structure and relationships.

Validation Area| Expected Configuration
Total Tables| 6
Fact Tables| 1
Dimension Tables| 5
Active Relationships| 5
Relationship Cardinality| One-to-Many
Cross-Filter Direction| Single
Date Table| Marked as Date Table
Dimension Keys| Unique within each dimension

Additional checks should confirm that dimension keys are nonblank, fact-table foreign keys match their corresponding dimension keys, and the relationships produce the expected filter behaviour.

10. Conclusion :

The Star Schema provides the foundation for the project's Power BI analytical environment.

By organizing transactional data into one central fact table and five supporting dimension tables, the model enables structured analysis across multiple business perspectives.

It supports the development of 50 DAX measures and six interactive dashboard pages covering executive performance, sales, profitability, inventory, customers and strategic business insights.

---

Project: Amazon India Ecommerce Business Analytics for Smarter Decisions and Strategic Growth
Case Study: Amazon India E-Commerce Business Analytics
Tool: Microsoft Power BI
Author: Bushra Khan

This is an independent academic portfolio project based on a publicly available Kaggle sample dataset. It is not affiliated with Amazon and does not represent Amazon's internal data or official business performance.
