# powerbi-sales-dashboard
An interactive Power BI dashboard that analyses sales, profit, customers and products across states, with year-over-year comparisons and dynamic Top-N filtering.


Objective

Give a business user a single place to answer questions like:

How are sales and profit trending compared with last year?
Which states and products drive the most sales and profit?
How many customers, orders and products are we dealing with, and what is the average value per order?
Data Model

Star-schema style model with 14 tables and 6 relationships.

Table	Purpose
sales_table	Fact table: orders, sales, quantity, profit
customer_table	Customer dimension
product_table	Product dimension
location_table	Location dimension (state, region)
DATETABLE	Date table used for time intelligence
TOP_RANK, Parameter	What-if style parameters for Top-N selection
sales_range_table	Threshold selector for conditional colouring
x_axis_Parameter, y_axis_Parameter	Field parameters for switching chart axes
CALCULATED_TABLE	Holder table for DAX measures
Key DAX Measures
Measure	What it does
TOTAL_SALES, TOTAL_PROFIT, TOTAL_QTY	Core aggregates
TOTAL_ORDERS, TOTAL_CUSTOMER, TOTAL_PRODUCT	Distinct counts
AVG_SALES_PERORDER, AVG_PROFIT_PERORDER	Average value per order
TOTAL_SALES_LY, TOTAL_PROFIT_LY	Previous-year values using SAMEPERIODLASTYEAR
YOY_SALES, YOY_PROFIT	YoY % change with 🟢 / 🔻 indicators
TOP_RANK_VAR_	Top-N states by profit using RANKX, driven by a parameter
Topn_product_sales_var	Top-N products by sales, driven by a parameter
sales_color	Conditional colour (green / red) against a chosen sales threshold
tittle_demographics	Dynamic chart title based on the Top-N selection
Features
Year-over-year KPI cards with up/down indicators
Dynamic Top-N state and product analysis
Conditional formatting based on a user-selected sales range
Switchable chart axes using field parameters
Reusable DAX user-defined functions (ly_measure)
Tools Used
Power BI Desktop
DAX
Power Query
