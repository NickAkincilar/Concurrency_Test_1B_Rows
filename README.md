# Concurrency_Test_1B_Rows
Basic concurrency test with unique queries


This is a concurrency test

1- Download the data from here:

https://github.com/NickAkincilar/Performance_Test_Snowflake_Databricks

2- Run this SQL script to create the fact and 2 dimensional tables & ingest the data:

https://github.com/NickAkincilar/Performance_Test_Snowflake_Databricks/blob/main/code/setup.sql

3- Run this to generate the 1B row table by replicating 240K 84 times.
```sql
 -- Upscale 240Kto 1B row table for Snowflake
CREATE OR REPLACE TABLE contoso_sales_1B AS
with cte as
(
SELECT 
  * 
FROM contoso_sales_240K 
order by order_date, store_id, product_id
)
select * from cte AS original
JOIN (
  SELECT seq4() as replicate_id
  FROM TABLE(GENERATOR(ROWCOUNT => 84))
) replicator
ON true;
```

4- Install Apache Jmeter and use this concurrency template. 
https://github.com/NickAkincilar/Concurrency_Test_1B_Rows/blob/main/DBX_Concurrency_Test__API_Public.jmx

5- Change the following variables under top level "Concurrency Demo" node properties:

- DBX_HOST:	youraccount.azuredatabricks.net
- DBX_WAREHOUSE_ID:	your_dbx_warehouse_id
- DBX_CATALOG:	your_dbx_catalog
- DBX_SCHEMA:	your_dbx_schema
- DBX_TOKEN:	your_dbx_token

6- Download this filter file and point FILENAME in FILTERS section of the template to your copy. These are 10K unique valid combination of week & storeid values that Jmeter will use for the WHERE clause in each query to make them unique.

https://github.com/NickAkincilar/Concurrency_Test_1B_Rows/blob/main/week_and_store_combos.csv




 This is the query that will be executed by Apache Jmeter by replacing variables with unique valid store and date ranges for each query
```sql
SELECT 
    s.STORE_NAME, 
    date_trunc('week', order_date) wk, 
    p.CATEGORY, 
    SUM(cs.QUANTITY) as TOTAL_QUANTITY, 
    SUM(cs.QUANTITY * p.UNIT_PRICE) as TOTAL_SALES, 
    current_timestamp() as dt
FROM dhunt_bench.default.contoso_sales_1b cs 
JOIN dhunt_bench.default.CONTOSO_STORES_interactive s ON cs.STORE_ID = s.STORE_ID 
JOIN dhunt_bench.default.CONTOSO_PRODUCTS_interactive p ON cs.PRODUCT_ID = p.PRODUCT_ID 
WHERE 
date_trunc('week', order_date) = '${myWeek}' 
and 
cs.store_id = ${myStoreId} 
GROUP BY ALL 
ORDER BY 1,2,3 DESC
```




