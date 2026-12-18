# PySpark 11: Replace the Silver-to-Gold notebook with a Materialized Lake View

This chapter continues the pipeline from [PySpark 10: Reuse a Spark session across serial notebooks](PySpark_10_Serial_Notebook_Session_Tag.md).

The result is the following data flow:

```text
Four CSV files
  -> Copy data to lh_bronze
  -> 01_bronze_to_silver.ipynb
  -> lh_silver.dbo.silver_adventureworks_sales
  -> Optional if_silver_to_gold_needed condition
  -> Refresh Materialized Lake View activity
  -> lh_gold.dbo.gold_monthly_territory_sales
```

Create the Materialized Lake View (MLV) once from the `create MLV.ipynb` notebook. Use the Data Pipeline activity to refresh MLVs after the Silver notebook succeeds.

> **Name consistency:** The notebook and screenshots use `lh_silver` as the source Lakehouse SQL catalog and `lh_gold` as the destination Lakehouse SQL catalog. The MLV name is `gold_monthly_territory_sales`.

## Navigation

- [Step 1: Prepare the Silver table](#step-1-prepare-the-silver-table)
- [Step 2: Create the MLV](#step-2-create-the-mlv)
- [Step 3: Add the MLV refresh activity](#step-3-add-the-mlv-refresh-activity)
- [Step 4: Verify the pipeline and lineage](#step-4-verify-the-pipeline-and-lineage)
- [Key points](#key-points)

# Step 1: Prepare the Silver table

Keep `01_bronze_to_silver.ipynb` and the copy loop from the previous chapter.

The Silver notebook reads the four AdventureWorksDW CSV files and writes this table:

```text
lh_silver.dbo.silver_adventureworks_sales
```

The table must contain the columns used by the MLV:

| Dimension or measure | Column |
|---|---|
| Calendar | `CalendarYear`, `MonthNumberOfYear`, `EnglishMonthName` |
| Territory | `SalesTerritoryRegion`, `SalesTerritoryCountry`, `SalesTerritoryGroup` |
| Run metadata | `PipelineRunId`, `LoadDate` |
| Measures | `OrderQuantity`, `Revenue` |
| Distinct counts | `SalesOrderNumber`, `CustomerKey` |

Run `01_bronze_to_silver.ipynb` by itself and confirm that `silver_adventureworks_sales` exists in `lh_silver`.

Do not use `02_silver_to_gold.ipynb` for the new Gold design. It writes the same result as a regular Delta table, while this chapter creates the Gold result as an MLV.

[Return to Navigation](#navigation)

# Step 2: Create the MLV

Open [`labdata/create MLV.ipynb`](labdata/create%20MLV.ipynb).

Attach the notebook to the Lakehouse that owns the MLV, `lh_gold`, and attach `lh_silver` so the SQL catalog is available.

The notebook contains the following SQL cell. Keep the source catalog and destination catalog names exact:

```sql
%%sql
CREATE MATERIALIZED LAKE VIEW IF NOT EXISTS gold_monthly_territory_sales AS
SELECT
    CalendarYear,
    MonthNumberOfYear,
    EnglishMonthName,
    SalesTerritoryRegion,
    SalesTerritoryCountry,
    SalesTerritoryGroup,
    PipelineRunId,
    LoadDate,
    SUM(OrderQuantity) AS UnitsSold,
    ROUND(SUM(Revenue), 2) AS Revenue,
    COUNT(DISTINCT SalesOrderNumber) AS OrderCount,
    COUNT(DISTINCT CustomerKey) AS CustomerCount
FROM lh_silver.dbo.silver_adventureworks_sales
GROUP BY
    CalendarYear,
    MonthNumberOfYear,
    EnglishMonthName,
    SalesTerritoryRegion,
    SalesTerritoryCountry,
    SalesTerritoryGroup,
    PipelineRunId,
    LoadDate;
```

The `lh_silver.dbo` prefix reads the table from the Silver Lakehouse. Because the MLV is created in the attached Gold Lakehouse, the destination name is reported as:

```text
lh_gold.dbo.gold_monthly_territory_sales
```

## 2.1 Run the notebook

1. Open `create MLV.ipynb`.
2. Confirm the default Lakehouse is `lh_gold`.
3. Confirm `lh_silver` is also attached and available.
4. Select **Run all**.

A successful run returns metrics similar to:

```text
Namespace:       lh_gold.dbo
MLVName:         gold_monthly_territory_sales
RefreshPolicy:   FullRefresh
Message:         Metrics successfully collected.
TotalRowsProcessed: 284
```

The exact row count depends on the data loaded into Silver.

## 2.2 Verify the MLV query

In the `lh_gold` SQL analytics endpoint or a SQL cell, run:

```sql
SELECT *
FROM lh_gold.dbo.gold_monthly_territory_sales
ORDER BY
    CalendarYear,
    MonthNumberOfYear,
    SalesTerritoryGroup,
    SalesTerritoryCountry,
    SalesTerritoryRegion,
    PipelineRunId,
    LoadDate;
```

Confirm that the MLV columns match the original Silver-to-Gold aggregation:

- `UnitsSold` = sum of `OrderQuantity`
- `Revenue` = rounded sum of `Revenue`
- `OrderCount` = count of distinct `SalesOrderNumber`
- `CustomerCount` = count of distinct `CustomerKey`

[Return to Navigation](#navigation)

# Step 3: Add the MLV refresh activity

Open the Data Pipeline and remove or disable the old Silver-to-Gold notebook branch. Keep the copy loop and the Bronze-to-Silver notebook.

The pipeline canvas should contain this order:

```text
ForEach_loop_all_files
  -> if_bronze_to_silver_needed
  -> if_silver_to_gold_needed
  -> Refresh MLV
```

## 3.1 Keep the source stages

Retain these pipeline elements:

- `ForEach_loop_all_files` for the four source CSV files.
- `if_bronze_to_silver_needed` with expression `@pipeline().parameters.bronze_to_silver`.
- `nb_bronze_to_silver` with the `01_bronze_to_silver.ipynb` notebook and session tag `AdventureWorksDW`.
- Base parameters `pipelineRunId` and `loadDate`.

Add an **On success** dependency from `if_bronze_to_silver_needed` to `if_silver_to_gold_needed`, and an **On success** dependency from `if_silver_to_gold_needed` to the refresh activity.

Set `silver_to_gold` to `false` if `02_silver_to_gold.ipynb` is no longer part of the pipeline. In this state, `if_silver_to_gold_needed` is **Inactive** and the refresh activity runs without creating a duplicate Gold table.

## 3.2 Create or select the MLV connection

Open **Manage** > **Connections**. Create or select a Fabric Materialized Lake View connection, for example:

```text
conn_mlv
```

The connection should point to the workspace and `lh_gold` Lakehouse that owns `gold_monthly_territory_sales`.

The connection is used only by the pipeline refresh activity. It does not replace the notebook's SQL source catalog or `lh_silver` attachment.

![Fabric Manage Connections showing the conn_mlv Materialized Lake View connection](images/mlv-connection.png)

## 3.3 Configure the Refresh Materialized Lake View activity

1. Add **Refresh Materialized Lake View** to the pipeline canvas.
2. Name the activity `refresh_gold_monthly_territory_sales`, or use a name that clearly identifies the Gold MLV lineage.
3. Select `conn_mlv` as the connection.
4. Add an **On success** dependency from `nb_bronze_to_silver` or the `if_bronze_to_silver_needed` condition.
5. Validate and run the pipeline.

The screenshot pipeline run should show:

```text
ForEach_loop_all_files          Succeeded
if_bronze_to_silver_needed      Succeeded
Refresh MLV                     Succeeded
```

The old `if_silver_to_gold_needed` activity may remain inactive if it has already been disabled or removed from the active branch. A clean final pipeline should omit it and the `02_silver_to_gold.ipynb` activity.

![Successful Fabric pipeline run with the MLV refresh activity](images/mlv-pipeline-run.png)

## 3.4 Pipeline parameters

The required parameters are:

| Parameter | Type | Default | Purpose |
|---|---|---|---|
| `src_files` | Array | `FactInternetSale.csv`, `DimCustomer.csv`, `DimDate.csv`, `DimSalesTerritory.csv` | Files copied to the Bronze Lakehouse |
| `pull_from_github` | Bool | `true` | Enables the GitHub copy branch |
| `bronze_to_silver` | Bool | `true` | Runs `01_bronze_to_silver.ipynb` |
| `silver_to_gold` | Bool | `false` | Bypasses the obsolete Silver-to-Gold notebook branch |

When the notebook-to-table Gold stage is removed completely, delete `silver_to_gold` and `if_silver_to_gold_needed`. The screenshot run represents a safe transition state in which the old condition remains but has no successful notebook branch.

[Return to Navigation](#navigation)

# Step 4: Verify the pipeline and lineage

## 4.1 Run the pipeline

1. Run the pipeline with `pull_from_github` and `bronze_to_silver` set to `true`.
2. Open **Monitor** and select the latest pipeline run.
3. Confirm that copy, Silver transformation, and MLV refresh succeed in that order.

The `Refresh MLV` activity refreshes the MLV lineage in the selected Lakehouse after the Silver notebook completes successfully.

In the screenshot run, the pipeline is **Succeeded** and the visible activity status is:

```text
ForEach_loop_all_files       Succeeded
if_bronze_to_silver_needed   Succeeded
if_silver_to_gold_needed     Inactive
Refresh MLV                  Succeeded
```

## 4.2 Inspect the MLV graph

Open `lh_gold` and select **Materialized lake views**.

The graph should show:

```text
silver_adventureworks_sales
  -> gold_monthly_territory_sales
```

Select `gold_monthly_territory_sales` to confirm:

- Schema: `dbo`
- Format: `Materialized lake view`
- Source: `lh_silver.dbo.silver_adventureworks_sales`

![Materialized lake view graph from the Silver table to the Gold MLV](images/mlv-lineage.png)

## 4.3 Check the completed refresh

After a successful pipeline run:

1. Open `lh_gold`.
2. Refresh the Materialized lake views graph.
3. Query `lh_gold.dbo.gold_monthly_territory_sales`.
4. Confirm the output matches the Silver source and run metadata.
5. Review the pipeline run duration and status in **Monitor**.

[Return to Navigation](#navigation)

# Key points

- Use `lh_silver.dbo.silver_adventureworks_sales` in the MLV definition.
- Create `gold_monthly_territory_sales` in the `lh_gold` Lakehouse.
- Keep `PipelineRunId` and `LoadDate` in the grouping keys to match the notebook aggregation.
- Set `silver_to_gold` to `false` during the transition, leaving `if_silver_to_gold_needed` inactive and omitting `02_silver_to_gold.ipynb` from the successful path.
- Remove `silver_to_gold`, `if_silver_to_gold_needed`, and `nb_silver_to_gold` when the pipeline is finalized.
- Add `conn_mlv` and the Refresh Materialized Lake View activity after the Silver success path.
- The refresh activity is downstream of the successful Silver notebook, so copy or Silver failures stop Gold refresh.

# References

- [Materialized lake views overview](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/overview-materialized-lake-view)
- [Create a materialized lake view](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/create-materialized-lake-view)
- [Refresh Materialized Lake View activity in Fabric Data Factory pipelines](https://learn.microsoft.com/en-us/fabric/data-factory/refresh-materialized-lake-view-activity)
