# PySpark 12: VACUUM, OPTIMIZE, and liquid clustering

Delta table maintenance addresses different needs:

| Operation | Purpose |
|---|---|
| `OPTIMIZE` | Compacts small files and, for liquid-clustered tables, applies the clustering layout. |
| `VACUUM` | Permanently removes old data files that are no longer referenced by the Delta table. |
| Liquid clustering | Declares columns that Fabric uses to organize table files for data skipping. |

Run these Spark maintenance commands from a Fabric notebook, Spark job definition, or the Lakehouse maintenance experience. They aren't SQL analytics endpoint or Warehouse SQL commands.

## Prerequisites

- A Fabric Lakehouse containing a regular Delta table to maintain.
- A Fabric Spark runtime compatible with the features you plan to use.
- Write access to the table.

The examples use `gold.sales_delta`; replace it with a regular Delta table in your Lakehouse. Avoid treating a materialized lake view as a regular table for manual maintenance; manage MLV refreshes through its Lakehouse experience.

## Compact files with OPTIMIZE

Frequent or small writes can leave a table with many small Parquet files. `OPTIMIZE` compacts eligible files:

```sql
OPTIMIZE gold.sales_delta;
```

You can run this in a Spark SQL notebook cell. Use table maintenance based on observed table layout and workload rather than running `OPTIMIZE` after every write.

## Apply liquid clustering

Liquid clustering is useful when queries commonly filter on particular columns and the access pattern can change over time. Unlike static partitioning, it doesn't create a directory for each distinct value. Define the clustering columns when creating a table:

```sql
CREATE TABLE gold.sales_delta (
    order_id BIGINT,
    order_date DATE,
    country STRING,
    revenue DECIMAL(12, 2)
) CLUSTER BY (order_date, country);
```

For an existing table, set or change the clustering columns with `ALTER TABLE`:

```sql
ALTER TABLE gold.sales_delta
CLUSTER BY (order_date, country);
```

The definition alone doesn't reorganize existing files. Run `OPTIMIZE` to apply the layout:

```sql
OPTIMIZE gold.sales_delta;
```

In Fabric Spark Runtime 2.0 and later, liquid clustering uses incremental optimization. `OPTIMIZE FULL` is also available in Runtime 2.0 and later when a deliberate table-wide reclustering is needed, such as after changing clustering keys:

```sql
OPTIMIZE gold.sales_delta FULL;
```

`OPTIMIZE FULL` can rewrite most or all of a large table, so reserve it for a planned reclustering rather than routine maintenance. In earlier runtimes, liquid-clustering optimization can rewrite substantially more data; check the runtime-specific guidance before scheduling it.

## Remove obsolete files with VACUUM

`VACUUM` removes files only when they are both unreferenced by the Delta log and older than the retention threshold. Preview the candidate files first:

```sql
VACUUM gold.sales_delta DRY RUN;
```

When the preview is expected, run the command using the table's configured/default retention:

```sql
VACUUM gold.sales_delta;
```

`VACUUM` permanently deletes files, so it can limit access to older table versions and time-travel history. Keep a retention period that accounts for long-running jobs, delayed readers, and recovery requirements. Don't shorten the retention threshold or disable its safety check without understanding those impacts.

## Suggested maintenance workflow

1. Inspect table size, file count, and query patterns before changing the layout.
2. Choose clustering columns that match common selective filters; avoid clustering on columns with no demonstrated workload benefit.
3. Run `OPTIMIZE` after sufficient data has accumulated, and monitor whether query performance improves.
4. Preview `VACUUM` with `DRY RUN`, then run it only when the retention and recovery requirements permit deletion.
5. Recheck query performance and storage after maintenance.

`OPTIMIZE` targets file layout and read efficiency; `VACUUM` targets storage cleanup. `VACUUM` by itself doesn't compact files or improve query performance.

## References

- [Delta table maintenance in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-engineering/delta-lake-table-maintenance)
- [Compact Delta tables](https://learn.microsoft.com/en-us/fabric/data-engineering/table-compaction)
- [VACUUM Delta tables](https://learn.microsoft.com/en-us/fabric/data-engineering/delta-lake-vacuum)
- [Apply liquid clustering on Delta tables](https://learn.microsoft.com/en-us/fabric/data-engineering/liquid-clustering)
