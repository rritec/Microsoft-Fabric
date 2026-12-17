# PySpark 10: Reuse a Spark session across serial notebooks

Use the **Session tag** on Fabric Data Pipeline notebook activities to request reuse of a Spark session across notebooks in the same pipeline run. This example processes free UCI Online Retail data through Bronze, Silver, and Gold using two notebooks:

1. Bronze to Silver: clean and type the raw transactions.
2. Silver to Gold: aggregate sales by month and country.

The second notebook reads the persisted Silver table. Do not rely on Python variables from the first notebook being available in the second.

## Dataset

Download the free [UCI Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail). The download is an Excel workbook. Export the `Online Retail` worksheet as `online_retail.csv`, then upload it to your Lakehouse under `Files/bronze/online_retail.csv`.

The dataset includes invoice number, stock code, description, quantity, invoice date, unit price, customer ID, and country.

## Prepare the notebooks

Create two notebooks in the same workspace and attach both to the Lakehouse that contains the Bronze, Silver, and Gold tables.

### Notebook 1: Bronze to Silver

Read the uploaded CSV, remove invalid or cancelled transactions, calculate each line amount, and write the result as a Delta table:

```python
from pyspark.sql import functions as F

bronze = (
    spark.read
    .option("header", True)
    .option("inferSchema", True)
    .csv("Files/bronze/online_retail.csv")
)

silver = (
    bronze
    .withColumn("InvoiceDate", F.to_timestamp("InvoiceDate", "M/d/yyyy H:mm"))
    .withColumn("Quantity", F.col("Quantity").cast("long"))
    .withColumn("UnitPrice", F.col("UnitPrice").cast("double"))
    .filter(F.col("InvoiceNo").isNotNull())
    .filter(~F.col("InvoiceNo").startswith("C"))
    .filter(F.col("InvoiceDate").isNotNull())
    .filter((F.col("Quantity") > 0) & (F.col("UnitPrice") >= 0))
    .withColumn("LineAmount", F.round(F.col("Quantity") * F.col("UnitPrice"), 2))
)

silver.write.format("delta").mode("overwrite").saveAsTable("silver_retail")
```

Run this notebook once on its own first to confirm the source path, date parsing, and table write work in your workspace.

### Notebook 2: Silver to Gold

Aggregate the saved Silver table. This notebook reads the table rather than depending on the first notebook's in-memory variables:

```python
from pyspark.sql import functions as F

silver = spark.read.table("silver_retail")

gold = (
    silver
    .withColumn("Month", F.date_format("InvoiceDate", "yyyy-MM"))
    .groupBy("Month", "Country")
    .agg(
        F.sum("Quantity").alias("UnitsSold"),
        F.round(F.sum("LineAmount"), 2).alias("Revenue"),
        F.countDistinct("InvoiceNo").alias("InvoiceCount"),
    )
)

gold.write.format("delta").mode("overwrite").saveAsTable("gold_monthly_sales")
```

## Build the pipeline

1. Create a Fabric data pipeline and add two **Notebook** activities.
2. Select the Bronze-to-Silver notebook in the first activity and the Silver-to-Gold notebook in the second.
3. Connect the first activity to the second with an **On success** dependency. The notebooks must run serially so the Gold step starts only after the Silver table is written.
4. In each activity's settings, set **Session tag** to the exact same value, for example `retail-medallion-run`.
5. Confirm both activities use the same workspace and compatible Lakehouse/environment settings, then save and run the pipeline.
6. Monitor both activity outcomes. Verify that `silver_retail` and `gold_monthly_sales` exist in the Lakehouse and inspect the Gold table.

## How session reuse works

The matching tag lets Fabric identify notebook activity runs that can share a Spark session. A tag is a reuse key, not a way to pass data between notebooks. Persist intermediate results to Lakehouse tables or files, and use an activity dependency to enforce order.

Session reuse is not guaranteed: runtime compatibility, session availability, capacity, or session expiry can cause a new session to be started. The pipeline should therefore produce the same correct tables whether a session is reused or newly created. Avoid relying on notebook variables, cached data, or session state for correctness.

## Practice checklist

- Upload the public dataset to the Lakehouse Bronze folder.
- Run each notebook independently and verify the Silver and Gold outputs.
- Set the same Session tag on both Notebook activities.
- Use an On success dependency to run Bronze-to-Silver before Silver-to-Gold.
- Compare pipeline activity results and confirm both output tables.
