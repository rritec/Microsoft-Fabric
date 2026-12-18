# PySpark 11: Replace the Silver-to-Gold notebook with a Materialized Lake View

This chapter continues the pipeline from [PySpark 10: Reuse a Spark session across serial notebooks](PySpark_10_Serial_Notebook_Session_Tag.md).

The proposed design removes `02_silver_to_gold.ipynb` and replaces its one aggregation with a **Materialized Lake View (MLV)** in the Gold schema:

```text
CSV files
  -> Bronze copy
  -> 01_bronze_to_silver.ipynb
  -> Silver table
  -> Refresh Materialized Lake View activity
  -> Gold MLV
```

The pipeline remains responsible for serial orchestration. The Silver-to-Gold MLV refresh starts only after the Bronze-to-Silver notebook succeeds.

> **One-time setup versus refresh:** Create the MLV once in Spark SQL. After source data changes, refresh the MLV by scheduling the pipeline or by adding the Fabric **Refresh Materialized Lake View** pipeline activity after the Silver notebook.

## Navigation

- [Step 1: Create and test the Silver table](#step-1-create-and-test-the-silver-table)
- [Step 2: Create the Gold MLV](#step-2-create-the-gold-mlv)
- [Step 3: Rebuild the pipeline](#step-3-rebuild-the-pipeline)
- [Step 4: Schedule post-pipeline refresh](#step-4-schedule-post-pipeline-refresh)
- [Verify the complete flow](#verify-the-complete-flow)
- [Key points](#key-points)

# Step 1: Create and test the Silver table

Keep the pipeline copy activity and `01_bronze_to_silver.ipynb` from chapter 10.

The first notebook must continue to write the cleaned and joined result:

```text
silver_adventureworks_sales
```

Verify that the table contains these columns used by the Gold aggregation:

- `CalendarYear`
- `MonthNumberOfYear`
- `EnglishMonthName`
- `SalesTerritoryRegion`
- `SalesTerritoryCountry`
- `SalesTerritoryGroup`
- `PipelineRunId`
- `LoadDate`
- `OrderQuantity`
- `Revenue`
- `SalesOrderNumber`
- `CustomerKey`

Run `01_bronze_to_silver.ipynb` first and confirm the Silver table exists. Do not run `02_silver_to_gold.ipynb` in this design.

[Return to Navigation](#navigation)

# Step 2: Create the Gold MLV

The MLV is created once, usually from a Spark SQL notebook or a one-time SQL setup script attached to the Lakehouse.

## 2.1 Create the Gold schema

```sql
CREATE SCHEMA IF NOT EXISTS gold;
```

## 2.2 Create the monthly territory sales MLV

Use the fully qualified Silver table name for your Lakehouse when it is not in the default SQL catalog. In the examples below, `lh_silver` is the SQL catalog name used in the existing Silver-to-Gold query.

```sql
CREATE MATERIALIZED LAKE VIEW IF NOT EXISTS gold.gold_monthly_territory_sales AS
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

If the Silver table is in the Lakehouse that owns the MLV, replace the source with the table name available in that Lakehouse:

```sql
FROM dbo.silver_adventureworks_sales
```

Or, when using Lakehouse schemas, use:

```sql
FROM silver.silver_adventureworks_sales
```

Use the fully qualified name that is visible in your Lakehouse SQL endpoint.

## 2.3 Preserve run-level dimensions

`PipelineRunId` and `LoadDate` remain in the MLV's grouping keys, matching the existing PySpark aggregation. This preserves the ability to trace or filter Gold output by the pipeline run that produced the Silver data.

If the business reporting result should contain only the latest load, remove `PipelineRunId` and `LoadDate` from both the `SELECT` and `GROUP BY` clauses. That is a reporting change; it must not be made silently.

## 2.4 Verify the MLV

```sql
SELECT *
FROM gold.gold_monthly_territory_sales
ORDER BY
    CalendarYear,
    MonthNumberOfYear,
    SalesTerritoryGroup,
    SalesTerritoryCountry,
    SalesTerritoryRegion,
    PipelineRunId,
    LoadDate;
```

Open **Lakehouse** > **Materialized lake views** to inspect the lineage from `silver_adventureworks_sales` to `gold_monthly_territory_sales`.

[Return to Navigation](#navigation) | [Continue to Step 3](#step-3-rebuild-the-pipeline)

# Step 3: Rebuild the pipeline

Remove the `02_silver_to_gold.ipynb` activity and the `silver_to_gold` pipeline parameter.

The pipeline canvas should contain this serial flow:

```text
ForEach copy
  -> 01_bronze_to_silver
  -> Refresh Materialized Lake View
```

## 3.1 Keep the copy and Silver stages

Retain from chapter 10:

- The parallel copy loop that loads the four CSV files.
- An `On success` dependency from the copy loop to the Bronze-to-Silver notebook condition.
- `nb_bronze_to_silver` with the `AdventureWorksDW` session tag.
- Pipeline parameters `src_files`, `pull_from_github`, and `bronze_to_silver`.

Remove:

- The `silver_to_gold` pipeline parameter.
- The `if_silver_to_gold_needed` condition.
- The `nb_silver_to_gold` notebook activity.

## 3.2 Add the Refresh Materialized Lake View activity

1. Add **Refresh Materialized Lake View** to the pipeline canvas.
2. Name the activity `refresh_gold_monthly_territory_sales`.
3. Create or select a connection to the Lakehouse.
4. Select the workspace and Lakehouse that contain the MLV.
5. Add an **On success** dependency from the Bronze-to-Silver notebook condition to the refresh activity.

The refresh activity is downstream from `nb_bronze_to_silver`, so a failed copy or Silver run prevents the Gold refresh.

At the time of writing, the activity refreshes all MLVs in the selected Lakehouse; an individual MLV cannot be selected as a separate refresh target. Keep unrelated MLV lineages separate if this refresh scope is not appropriate.

## 3.3 Configure pipeline parameters

| Parameter | Type | Default | Purpose |
|---|---|---|---|
| `src_files` | Array | Four AdventureWorksDW CSV names | Files copied into `Files/AdventureWorksDW/` |
| `pull_from_github` | Bool | `true` | Enables the GitHub copy branch |
| `bronze_to_silver` | Bool | `true` | Runs the Bronze-to-Silver notebook |

The pipeline is now a one-notebook orchestration, with the Gold operation performed by the MLV refresh activity.

[Return to Navigation](#navigation) | [Continue to Step 4](#step-4-schedule-post-pipeline-refresh)

# Step 4: Schedule post-pipeline refresh

Schedule the pipeline if the pipeline trigger should control the refresh cadence.

1. Open the pipeline.
2. Select **Schedule**.
3. Create or edit a pipeline trigger.
4. Set the repeat interval, start date, time zone, and end date if required.
5. Enable the trigger and monitor the run in **Monitor**.

Because the pipeline refresh activity has an `On success` dependency after the Bronze-to-Silver notebook, every scheduled successful pipeline run follows this order:

1. Copy source files.
2. Run the Bronze-to-Silver notebook.
3. Refresh the Lakehouse MLV lineage.

This is the appropriate pattern when the pipeline controls both data arrival and Gold freshness.

## Alternative: event-triggered MLV refresh

Fabric also supports event-triggered MLV refresh schedules for Notebook and ADF pipeline job completion events. This is a preview feature and may depend on auto-created Fabric items.

Use this alternative when you do not want to add a refresh activity to the pipeline:

1. Open the Lakehouse.
2. Select **Materialized lake views** and then **Manage**.
3. Select **Manage schedules**.
4. Select **New schedule**.
5. Choose the Gold MLV or the appropriate lineage scope.
6. Set **Refresh type** to **Event-triggered**.
7. Select **Job events** as the event source.
8. Configure the pipeline completion event for this pipeline.
9. Save and test by running the pipeline once.

Event-triggered refresh is preview functionality and should be tested in the target capacity. For the most explicit dependency and version-stable orchestration, the pipeline refresh activity is the clearer design.

[Return to Navigation](#navigation) | [Continue to Verification](#verify-the-complete-flow)

# Verify the complete flow

1. Run `01_bronze_to_silver.ipynb` and confirm `silver_adventureworks_sales` exists.
2. Create or update `gold.gold_monthly_territory_sales`.
3. Run the pipeline once with `pull_from_github` and `bronze_to_silver` enabled.
4. Confirm the pipeline activity completes in this order:
   - Copy source files
   - Bronze-to-Silver notebook
   - Refresh Materialized Lake View
5. Open the Gold MLV and confirm:
   - `UnitsSold` is the sum of `OrderQuantity`.
   - `Revenue` is the rounded sum of `Revenue`.
   - `OrderCount` is the distinct `SalesOrderNumber` count.
   - `CustomerCount` is the distinct `CustomerKey` count.
6. Confirm no `nb_silver_to_gold` activity is present.
7. Confirm a scheduled or event-triggered run refreshes Gold after the Silver table succeeds.
8. Review **Monitor** and **Recent runs** for pipeline and MLV refresh status.

[Return to Navigation](#navigation)

# Key points

- Keep the Bronze-to-Silver notebook. Remove the separate Silver-to-Gold notebook.
- Create the Gold MLV once with `CREATE MATERIALIZED LAKE VIEW`.
- Materialize the existing monthly territory aggregation instead of writing another Delta table.
- Add the Fabric **Refresh Materialized Lake View** activity after the Bronze-to-Silver notebook when the pipeline must guarantee post-load refresh order.
- Schedule the pipeline to combine ingestion, Silver transformation, and Gold refresh.
- A time-based or event-triggered MLV schedule may be used independently, but pipeline completion dependencies are easiest to observe in pipeline Monitor.
- Check the target Fabric capacity for preview features and the latest MLV limitations.

# References

- [Materialized lake views overview](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/overview-materialized-lake-view)
- [Create a materialized lake view](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/create-materialized-lake-view)
- [Refresh Materialized Lake View activity in Fabric Data Factory pipelines](https://learn.microsoft.com/en-us/fabric/data-factory/refresh-materialized-lake-view-activity)
- [Schedule a materialized lake view refresh](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/schedule-lineage-run)
