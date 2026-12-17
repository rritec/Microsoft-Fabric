# PySpark 10: Reuse a Spark session across serial notebooks

Use the **Session tag** on Fabric Data Pipeline notebook activities to request reuse of a Spark session across notebooks in the same pipeline run. This example processes [AdventureWorksDW](https://github.com/rritec/POWERBI/tree/master/02.%20Labdata/AdventureWorksDW) data through Bronze, Silver, and Gold using two notebooks:

1. Bronze to Silver: clean the internet sales facts and join customer, date, and territory dimensions.
2. Silver to Gold: aggregate sales by year, month, and territory.

The second notebook reads the persisted Silver table. Do not rely on Python variables from the first notebook being available in the second.

## Dataset

Download these CSV files from the [AdventureWorksDW labdata folder](https://github.com/rritec/POWERBI/tree/master/02.%20Labdata/AdventureWorksDW):

- [`FactInternetSale.csv`](https://github.com/rritec/POWERBI/blob/master/02.%20Labdata/AdventureWorksDW/FactInternetSale.csv)
- [`DimCustomer.csv`](https://github.com/rritec/POWERBI/blob/master/02.%20Labdata/AdventureWorksDW/DimCustomer.csv)
- [`DimDate.csv`](https://github.com/rritec/POWERBI/blob/master/02.%20Labdata/AdventureWorksDW/DimDate.csv)
- [`DimSalesTerritory.csv`](https://github.com/rritec/POWERBI/blob/master/02.%20Labdata/AdventureWorksDW/DimSalesTerritory.csv)

Upload them to the Lakehouse under `Files/bronze/` with the same filenames. The fact table contains order, product, customer, territory, quantity, and sales amounts. The dimensions add customer attributes, calendar attributes, and sales territory names.

## Prepare the notebooks

Create two notebooks in the same workspace and attach both to the Lakehouse that contains the Bronze, Silver, and Gold tables.

In the first code cell of **each** notebook, define the pipeline inputs and mark that cell as a **parameter cell**:

```python
pipelineRunId = ""
loadDate = ""
```

The pipeline will override these defaults. For a manual notebook run, set `pipelineRunId` to a run label and `loadDate` to an ISO date such as `2026-12-17`. Validate the inputs in the next cell:

```python
from datetime import datetime

if not pipelineRunId or not loadDate:
    raise ValueError("pipelineRunId and loadDate must be supplied")

try:
    datetime.strptime(loadDate, "%Y-%m-%d")
except ValueError as exc:
    raise ValueError("loadDate must use the YYYY-MM-DD format") from exc
```

### Notebook 1: Bronze to Silver

Read the uploaded fact and dimension CSV files, filter incomplete sales rows, add calendar and territory attributes, and write the result as a Delta table:

```python
from pyspark.sql import functions as F

fact = (
    spark.read
    .option("header", True)
    .option("inferSchema", True)
    .csv("Files/bronze/FactInternetSale.csv")
)

customer = (
    spark.read
    .option("header", True)
    .option("inferSchema", True)
    .csv("Files/bronze/DimCustomer.csv")
    .select(
        "CustomerKey",
        "FirstName",
        "LastName",
        "Gender",
        "EnglishEducation",
        "EnglishOccupation",
    )
)

date = (
    spark.read
    .option("header", True)
    .option("inferSchema", True)
    .csv("Files/bronze/DimDate.csv")
    .select(
        F.col("DateKey"),
        F.col("CalendarYear"),
        F.col("MonthNumberOfYear"),
        F.col("EnglishMonthName"),
        F.col("FullDateAlternateKey"),
    )
)

territory = (
    spark.read
    .option("header", True)
    .option("inferSchema", True)
    .csv("Files/bronze/DimSalesTerritory.csv")
    .select(
        "SalesTerritoryKey",
        "SalesTerritoryRegion",
        "SalesTerritoryCountry",
        "SalesTerritoryGroup",
    )
)

silver = (
    fact
    .withColumn("OrderDate", F.to_timestamp("OrderDate", "yyyy-MM-dd HH:mm:ss.SSS"))
    .filter(F.col("SalesOrderNumber").isNotNull())
    .filter((F.col("OrderQuantity") > 0) & (F.col("SalesAmount").isNotNull()))
    .join(customer, "CustomerKey", "left")
    .join(date, fact["OrderDateKey"] == date["DateKey"], "left")
    .join(territory, "SalesTerritoryKey", "left")
    .withColumn("Revenue", F.round(F.col("SalesAmount"), 2))
    .withColumn("PipelineRunId", F.lit(pipelineRunId))
    .withColumn("LoadDate", F.to_date(F.lit(loadDate), "yyyy-MM-dd"))
)

silver.write.format("delta").mode("overwrite").saveAsTable("silver_adventureworks_sales")
```

Run this notebook once on its own first to confirm the source paths, key joins, date parsing, and table write work in your workspace.

### Notebook 2: Silver to Gold

Aggregate the saved Silver table. This notebook reads the table rather than depending on the first notebook's in-memory variables:

```python
from pyspark.sql import functions as F

silver = spark.read.table("silver_adventureworks_sales")

gold = (
    silver
    .groupBy(
        "CalendarYear",
        "MonthNumberOfYear",
        "EnglishMonthName",
        "SalesTerritoryRegion",
        "SalesTerritoryCountry",
        "SalesTerritoryGroup",
        "PipelineRunId",
        "LoadDate",
    )
    .agg(
        F.sum("OrderQuantity").alias("UnitsSold"),
        F.round(F.sum("Revenue"), 2).alias("Revenue"),
        F.countDistinct("SalesOrderNumber").alias("OrderCount"),
        F.countDistinct("CustomerKey").alias("CustomerCount"),
    )
    .orderBy(
        "CalendarYear",
        "MonthNumberOfYear",
        "SalesTerritoryGroup",
        "SalesTerritoryCountry",
        "SalesTerritoryRegion",
        "PipelineRunId",
        "LoadDate",
    )
)

gold.write.format("delta").mode("overwrite").saveAsTable("gold_monthly_territory_sales")
```

## Build the pipeline

1. Create a Fabric data pipeline and add two **Notebook** activities.
2. Select the Bronze-to-Silver notebook in the first activity and the Silver-to-Gold notebook in the second.
3. Connect the first activity to the second with an **On success** dependency. The notebooks must run serially so the Gold step starts only after the Silver table is written.
4. In each activity's settings, set **Session tag** to the exact same value, for example `adventureworks-medallion-run`.
5. Add a string pipeline parameter named `loadDate`, and provide its value in `YYYY-MM-DD` format (for example, `2026-12-17`).
6. In each Notebook activity's **Base parameters**, map `pipelineRunId` to `@pipeline().RunId` and `loadDate` to `@pipeline().parameters.loadDate`.
7. Confirm both activities use the same workspace and compatible Lakehouse/environment settings, then save and run the pipeline.
8. Monitor both activity outcomes. Verify that `silver_adventureworks_sales` and `gold_monthly_territory_sales` exist in the Lakehouse and inspect the Gold table's `PipelineRunId` and `LoadDate` columns.

## How session reuse works

The matching tag lets Fabric identify notebook activity runs that can share a Spark session. A tag is a reuse key, not a way to pass data between notebooks. Persist intermediate results to Lakehouse tables or files, and use an activity dependency to enforce order.

Session reuse is not guaranteed: runtime compatibility, session availability, capacity, or session expiry can cause a new session to be started. The pipeline should therefore produce the same correct tables whether a session is reused or newly created. Avoid relying on notebook variables, cached data, or session state for correctness.

## Practice checklist

- Upload the AdventureWorksDW fact and dimension CSV files to the Lakehouse Bronze folder.
- Run each notebook independently and verify the Silver and Gold outputs.
- Set the same Session tag on both Notebook activities.
- Pass the same pipeline run ID and load date to both notebooks using Base parameters.
- Use an On success dependency to run Bronze-to-Silver before Silver-to-Gold.
- Compare pipeline activity results and confirm both output tables.
- Check that the Gold table contains year, month, territory, revenue, unit, customer totals, and the supplied run metadata.
