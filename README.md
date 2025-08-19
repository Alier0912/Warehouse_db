# Warehouse and Retail Sales Analysis

-  Welcome! This project explores and analyzes warehouse and retail sales data to uncover trends, supplier performance, and actionable business insights.

----
-  CREATING TABLE FOR OUR DATASET
```sql
CREATE TABLE warehouse(
year INT,
month INT,
supplier VARCHAR(50),
item_code VARCHAR(50),
item_description VARCHAR(200),
item_type VARCHAR(50),
retail_sales FLOAT,
retail_transfers FLOAT,
warehouse_sales FLOAT
)
```

*Data was inserted in the PG Admin , lets view it*
```sql
SELECT * FROM warehouse LIMIT 10000
```

### DATA CLEANING & PREPARATION
*checking for null values*
```sql
SELECT * FROM warehouse
WHERE year IS NULL 
OR month IS NULL
OR supplier IS NULL
OR item_code IS NULL
OR item_description IS NULL
OR item_type IS NULL
OR retail_sales IS NULL
OR retail_transfers IS NULL
OR warehouse_sales IS NULL
```

-  supplier column has some null values and retail_sales too
-  for supplier , we will replace nulls with Unknown , also item_type with unknown and retail_sales we drop the rows
  
```sql
UPDATE warehouse
SET supplier = 'Unknown', item_type = 'Unknown'
WHERE supplier IS NULL OR item_type IS NULL;
```

```sql
DELETE FROM warehouse
WHERE retail_sales IS NULL
```

*checking for duplicates*

```sql
SELECT 
COUNT(*), year, month, supplier, item_code, item_description, item_type
FROM warehouse
GROUP BY year, month, supplier, item_code, item_description, item_type
HAVING COUNT(*) > 1;
```

no duplicates found 

### BUSINESS QUESTIONS  & ANALYSIS
*our dataset is ready for analysis*
1. Superier efficiency , identifying peak month of supply

```sql
SELECT 
DISTINCT month,
COUNT(*) AS total_supplies
FROM warehouse
GROUP BY 1
ORDER BY 2 DESC
```

2. Trend of supplies over the recent years

```sql
SELECT
      year,
      COUNT(*) AS total_supplies
FROM warehouse
GROUP BY year
ORDER BY 2 DESC
```

3. Top 10 suppliers by total supplies

```sql
SELECT
        supplier,
        COUNT(*) AS total_supplies,
        ROUND(SUM(retail_sales)::integer,0) AS retail_sales,
        ROUND(SUM(warehouse_sales)::integer,0) AS warehouse_sales
FROM warehouse
GROUP BY 1
ORDER BY 2 DESC
LIMIT 10
```

4. Identifying top  brought items based on retail sales & warehouse sales

```sql
SELECT
        item_type,
        ROUND(SUM(retail_sales)::integer,0) AS retail_sales,
        ROUND(SUM(warehouse_sales)::integer,0) AS warehouse_sales,
        COUNT(*) AS total_items
FROM warehouse
WHERE warehouse_sales > 0
GROUP BY 1
ORDER BY 2 DESC
LIMIT 5
```

5. Is there a correlation between retail sales and warehouse sales?

```sql
SELECT
        ROUND(CORR(retail_sales, warehouse_sales)::integer, 2) AS correlation
FROM warehouse
```

6. Identifying most retailed transferred items

```sql
SELECT
        item_type,
        ROUND(SUM(retail_transfers)::integer,0) AS total_retail_transfers,
        COUNT(*) AS total_items
FROM warehouse
WHERE retail_transfers > 0
GROUP BY 1
ORDER BY 2 DESC
```

## Data Cleaning Process

To ensure high-quality analysis, the following data cleaning steps were performed:

- **Null Value Handling:**  
  - Replaced missing values in the `supplier` and `item_type` columns with `'Unknown'`.
  - Removed rows where `retail_sales` was null, as these are critical for sales analysis.

- **Duplicate Check:**  
  - Checked for duplicate records based on all key columns (`year`, `month`, `supplier`, `item_code`, `item_description`, `item_type`).
  - No duplicates were found.

These steps ensured a reliable and consistent dataset for further analysis.

----

## Findings & Insights

### 1. Peak Supply Months
- Identified the months with the highest number of supplies, helping to pinpoint seasonal trends and operational peaks.

### 2. Yearly Supply Trends
- Analyzed supply trends over recent years, revealing growth patterns and potential market shifts.

### 3. Top Suppliers
- Ranked suppliers by total supplies, retail sales, and warehouse sales.
- The top 10 suppliers contribute significantly to overall sales, indicating strong partnerships.

### 4. Best-Selling Items
- Highlighted item types with the highest retail and warehouse sales.
- Certain product categories consistently outperform others, suggesting customer preferences.

### 5. Retail vs. Warehouse Sales Correlation
- Calculated the correlation between retail and warehouse sales.
- The relationship provides insight into how warehouse activity translates to retail performance.

### 6. Most Transferred Items
- Identified item types with the highest retail transfers, indicating popular products for redistribution.

----

## Recommendations

- **Strengthen Supplier Relationships:**  
  Focus on nurturing partnerships with top-performing suppliers to maintain and grow supply chain efficiency.

- **Optimize Inventory for Peak Months:**  
  Prepare for high-supply months by adjusting inventory and staffing to meet demand.

- **Promote Best-Selling Items:**  
  Invest in marketing and stock management for top-selling item types to maximize revenue.

- **Monitor Underperforming Categories:**  
  Investigate and address reasons behind lower sales in certain categories to improve overall performance.

- **Leverage Correlation Insights:**  
  Use the correlation between warehouse and retail sales to forecast demand and optimize logistics.

- **Enhance Data Quality:**  
  Continue regular data cleaning and validation to support accurate, actionable insights.

  ----

-  Thank you for exploring this analysis! With these insights and recommendations, your warehouse operations can become more data-driven
