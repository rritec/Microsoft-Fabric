# PySpark 11: Materialized lake views

Materialized lake views (MLVs) let you define SQL transformations over Lakehouse tables and other MLVs. Fabric stores the results, tracks dependencies and lineage, and can refresh dependent views in order. This example creates Bronze source tables, then builds Silver and Gold MLVs.

## Prerequisites

- A Fabric workspace with a Lakehouse that has **Lakehouse schemas** enabled.
- A Spark SQL notebook attached to that Lakehouse.
- Permission to create and manage tables and materialized lake views.

## Create sample Bronze tables

In a Spark SQL cell, create small source tables and add sample data. Run the inserts once to avoid duplicating rows:

```sql
CREATE SCHEMA IF NOT EXISTS bronze;

CREATE TABLE IF NOT EXISTS bronze.products (
    product_id INT,
    product_name STRING,
    price DOUBLE
);

INSERT INTO bronze.products VALUES
    (101, 'Laptop', 1200.50),
    (102, 'Smartphone', 699.99),
    (103, 'Tablet', 450.00);

CREATE TABLE IF NOT EXISTS bronze.orders (
    order_id INT,
    product_id INT,
    quantity INT,
    order_date DATE
);

INSERT INTO bronze.orders VALUES
    (1001, 101, 2, '2025-06-01'),
    (1002, 103, 1, '2025-06-02'),
    (1003, 102, 3, '2025-06-03');
```

For incremental refresh scenarios, enable Change Data Feed on the source tables:

```sql
ALTER TABLE bronze.products
SET TBLPROPERTIES (delta.enableChangeDataFeed = true);

ALTER TABLE bronze.orders
SET TBLPROPERTIES (delta.enableChangeDataFeed = true);
```

Change Data Feed is helpful for refresh planning; it doesn't replace configuring and running an MLV refresh.

## Define Silver and Gold MLVs

Create a Silver view that joins and enriches the source tables, then a Gold view that aggregates the Silver results:

```sql
CREATE SCHEMA IF NOT EXISTS silver;
CREATE SCHEMA IF NOT EXISTS gold;

CREATE MATERIALIZED LAKE VIEW IF NOT EXISTS silver.cleaned_order_data AS
SELECT
    o.order_id,
    o.order_date,
    o.product_id,
    p.product_name,
    o.quantity,
    p.price,
    o.quantity * p.price AS revenue
FROM bronze.orders AS o
JOIN bronze.products AS p
    ON o.product_id = p.product_id;

CREATE MATERIALIZED LAKE VIEW IF NOT EXISTS gold.product_sales_summary AS
SELECT
    product_id,
    product_name,
    SUM(quantity) AS total_quantity_sold,
    SUM(revenue) AS total_revenue,
    ROUND(AVG(revenue), 2) AS average_order_value
FROM silver.cleaned_order_data
GROUP BY product_id, product_name;
```

Check the Gold results:

```sql
SELECT * FROM gold.product_sales_summary;
```

## Manage refresh and lineage

1. Return to the Lakehouse and open **Materialized lake views**.
2. Select **Manage** to inspect the lineage from the Bronze tables through Silver to Gold.
3. Use **Manage schedules** to create a refresh schedule and select the views to refresh.
4. Review the run status and details under **Recent runs**.

Fabric uses the MLV dependencies to determine refresh order. A downstream view is refreshed after its upstream dependencies. For regular operation, configure refresh through the Lakehouse lineage and schedule experience rather than orchestrating the MLV refresh manually in a notebook.

## Key points

- An MLV stores the result of its definition; it isn't a regular, non-materialized SQL view.
- Define transformations with Spark SQL using `CREATE MATERIALIZED LAKE VIEW`.
- Use schemas to organize Bronze source tables and Silver/Gold MLVs.
- Refreshes are separate operations. Configure a schedule or run a refresh from the MLV management experience to keep results current.
- Check the current Fabric documentation for supported query patterns and refresh behavior.

## References

- [Get started with materialized lake views](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/get-started-with-materialized-lake-views)
- [What are materialized lake views?](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/overview-materialized-lake-view)
- [Optimal refresh for materialized lake views](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/refresh-materialized-lake-view)
