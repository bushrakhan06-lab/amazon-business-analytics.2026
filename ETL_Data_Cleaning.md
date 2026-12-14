ETL Process & Data Cleaning Documentation.

1. Introduction :

This document describes the ETL (Extract, Transform, Load) process performed for the Multi-Dimensional Business Analytics for Smarter Decisions and Strategic Growth project.

The objective of the ETL process was to prepare the raw Amazon India e-commerce sample dataset for accurate business analysis and interactive dashboard development using Microsoft Power BI.

Data preparation was carried out using Power Query Editor in Power BI Desktop.

2. Dataset Overview :

Attribute| Details
Dataset Name| Amazon India Sales Data 2026 
Data Source| Kaggle
Data Type| Secondary Data
File Format| Excel
Total Records| 1,000
Total Columns| 44
Date Range| 01 January – 31 December 2026
Business Domain| E-Commerce

The dataset contains information about orders, customers, products, sales, profitability, inventory, delivery, returns and customer satisfaction.

3. ETL Workflow :

The ETL process consisted of three major stages:

1. Extract: Import the source dataset from Microsoft Excel into Power BI.
2. Transform: Clean, validate and prepare the imported data using Power Query Editor.
3. Load: Apply the transformations and load the prepared data into the Power BI data model.

4. Data Extraction :

The source dataset was obtained from Kaggle and stored in Microsoft Excel format.

Extraction Steps :
1. Opened Microsoft Power BI Desktop.
2. Created a new blank Power BI report.
3. Selected the Excel workbook through the Get Data option.
4. Connected to the source workbook.
5. Selected the Excel table named "tblAmazonSales" instead of importing the entire worksheet.
6. Selected Transform Data to open Power Query Editor.
7. Renamed the imported query to "Amazon Data".

Output: The source dataset was successfully imported into Power Query Editor for further processing.

5. Data Transformation & Cleaning :

Data transformation was performed to improve data consistency, usability and quality.

5.1 Column Name and Structure Review :
- Reviewed the imported dataset structure.
- Examined the available 44 columns.
- Checked column names and their corresponding business meanings.
- Confirmed that the imported table contained the expected dataset fields.

5.2 Data Type Validation :

Reviewed and validated the data types of the imported columns.

Data Category| Expected Data Type
Order ID| Text
Order Date| Date
Month| Text
Year| Whole Number
Customer ID| Text
Customer Name| Text
Geography Fields| Text
Product and Brand Fields| Text
Quantity| Whole Number
Unit Price| Decimal Number
Discount %| Percentage or Decimal Number
Sales and Profit Fields| Decimal Number
Delivery Days| Whole Number
Customer Rating| Decimal Number
Inventory Level| Whole Number

Data types were checked to ensure that numerical calculations, date-based analysis and categorical filtering could work correctly.

5.3 Month Column Transformation :

The original Month column was reviewed and replaced with a full month-name column derived from Order Date.

The following Power Query M expression was used:

Date.MonthName([Order Date])

The resulting column was assigned the Text data type.

This transformation enabled more readable month-based reporting. Chronological sorting was handled separately in the date dimension.

5.4 Missing Value Handling :

Missing values were reviewed and handled according to their business meaning.

Column| Missing Values| Treatment
Return Reason| 940| Replaced with "Not Applicable"
Customer Rating| 322| Left blank

Return Reason: Blank values were replaced with "Not Applicable" because a missing return reason should not automatically be interpreted as a specific return reason.

Customer Rating: Missing ratings were retained as blank values to avoid introducing artificial customer feedback or affecting average rating calculations.

5.5 Text Data Cleaning :

The Trim and Clean transformations were applied to text columns.

- Trim: Removed unnecessary leading and trailing spaces.
- Clean: Removed non-printable characters from text values.

These transformations helped improve text consistency and reduce issues during filtering, grouping and categorical analysis.

5.6 Data Quality Validation :

Power Query's data profiling features were used to inspect the dataset.

The following options were reviewed:
- Column Quality
- Column Distribution
- Column Profile

The dataset was examined for:
- Valid values
- Errors
- Empty values
- Data distribution
- Unexpected or inconsistent entries

The available data quality indicators were reviewed before loading the transformed dataset.

6. Data Loading :

After completing the required cleaning and transformation activities:

1. Reviewed the applied transformation steps.
2. Checked the transformed column structure.
3. Confirmed the expected data types.
4. Checked for visible data errors.
5. Selected Close & Apply to load the prepared data into Power BI Desktop.

The transformed dataset was loaded into the Power BI model under the table name "Amazon Data".

7. ETL Process Summary :

Stage| Activities Performed
Extraction| Imported the Excel table "tblAmazonSales"
Query Preparation| Renamed the query to "Amazon Data"
Data Type Validation| Reviewed and corrected column data types
Date Transformation| Generated full month names from Order Date
Missing Value Handling| Replaced missing Return Reason values and retained blank Customer Rating values
Text Cleaning| Applied Trim and Clean
Data Profiling| Reviewed quality, distribution and column profiles
Validation| Checked the transformed data for visible errors
Loading| Loaded the prepared data into Power BI

8. ETL Outcome :

The ETL process prepared the source dataset for subsequent data modelling, DAX measure development and dashboard creation.

The cleaned dataset served as the central fact table in the project's Star Schema data model.

The prepared data supported further analysis of:

- Sales and revenue performance
- Product and category performance
- Profitability and financial metrics
- Customer behaviour
- Inventory and stock status
- Order fulfilment and delivery performance
- Returns and customer satisfaction

9. Tools & Technologies Used :

Tool / Feature| Purpose
Microsoft Excel| Source dataset
Power BI Desktop| Business intelligence environment
Power Query Editor| Data extraction and transformation
Power Query M| Date transformation expression
Data Profiling| Data quality inspection
ETL Methodology| Data preparation workflow

10. Important Data Considerations :

- The project uses a secondary sample dataset obtained from Kaggle.
- The dataset should not be interpreted as verified internal Amazon business data.
- Missing customer ratings were retained as blank values rather than replaced with assumed ratings.
- The "Not Applicable" value in Return Reason represents a missing or non-applicable entry; it does not independently establish whether an order was returned.
- The source dataset's stated date range extends through 31 December 2026. Any future-dated records should be treated according to their actual source context and should not automatically be described as completed historical transactions.

11. Conclusion :

The ETL process established a structured and consistent dataset for Power BI analysis.

By importing, transforming, cleaning, profiling and validating the source data, the project created a foundation for reliable data modelling, DAX calculations and interactive business analytics dashboards.

---

Project: Amazon India Ecommerce Business Analytics for Smarter Decisions and Strategic Growth
Case Study: Amazon India E-Commerce Business Analytics
Tool: Microsoft Power BI – Power Query Editor
