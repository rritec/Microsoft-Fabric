# Microsoft Fabric Forward Deployed Engineer (FDE) Training

**Hands-on Microsoft Fabric course by RamReddy Myla, RR ITEC / DataHexa.**

![Course Badge](https://img.shields.io/badge/course-Microsoft%20Fabric-blue)

## Start free

- 🎬 **First 15 lessons free:** https://datahexa.com/course/microsoft-fabric/
- 🛠️ **Free Hands-On Workshop** — every Saturday 9:00–10:00 AM EST / 7:30–8:30 PM IST, from Jan 2, 2027. Register free: https://forms.gle/TK6xKtEGJqa4q6bz8
- 📺 **Daily Fabric lessons:** [YouTube @RRITEC](https://www.youtube.com/@RRITEC)
- **Choose how you learn:** Self-paced $250 (180 days) · Self-guided $500 · Instructor-led $600 (60 days, join anytime, no prerequisites). Details: https://datahexa.com/course/microsoft-fabric/
- ⭐ Star this repo to follow new labs. Questions? Open an issue or join the Saturday workshop.

## Preface

This book is a practical, hands-on course in Microsoft Fabric. Each chapter pairs short explanations with labs, notebooks, and walkthroughs that you run yourself, so the concepts stick because you have built them.

It is written with a Forward Deployed Engineer (FDE) mindset: learn to **build** a working solution, **deploy** it the way a professional team would, and **explain** it clearly to the business. That combination — engineering depth plus customer-facing clarity — is what the chapters below train, one module at a time.

## Who this course is for

- Data engineers and analysts who want to work end to end in Microsoft Fabric.
- Azure data professionals moving their skills to Fabric's unified platform.
- Forward Deployed Engineers and consultants who build solutions with customers.
- Anyone preparing for Fabric-focused roles or interviews.

## What you will be able to do

- Build Lakehouses on Delta Lake and manage schema evolution and time travel.
- Query Lakehouse data through the SQL analytics endpoint.
- Write Python and PySpark in Fabric notebooks, including custom modules.
- Ingest and orchestrate data with data pipelines and dataflows.
- Apply notebook data engineering patterns, from file ingestion to Bronze-to-Silver transformations.
- Use Power BI with Fabric data (full material in the rritec/POWERBI repository).
- Create and manage a Data Warehouse with T-SQL.
- Configure environments and libraries for repeatable notebook work.
- Work with Eventhouse and KQL (full material in the rritec/Azure-Data-Explorer repository).
- Build real-time intelligence solutions with dashboards, reports, and alerts.
- Deploy Fabric items with DevOps and CI/CD deployment pipelines.
- Choose architecture patterns for Fabric solutions.
- Prepare for interviews and practice with project-style exercises.

## How to use this book

1. Follow the chapters in order, from Chapter 1 to Chapter 15; later chapters build on earlier ones.
2. Do the lab after each lesson — open the linked Markdown walkthrough or notebook and run it yourself.
3. Use the sample files in [lab-data/](<lab-data/>) for the exercises, and the notebooks in [setup-notebooks/](<setup-notebooks/>) to set up your workspace.
4. ⭐ Star this repo to follow new labs, and ask questions by opening an issue or joining the Saturday workshop.

## Table of contents

| Chapter | Title | Focus |
| --- | --- | --- |
| 1 | [Fabric Foundations](<m01-fabric-foundations/>) | What Microsoft Fabric is and how its experiences fit together. |
| 2 | [Lakehouse and Delta Lake](<m02-lakehouse-and-delta-lake/>) | Lakehouse, Delta tables, table formats, and schema evolution. |
| 3 | [SQL Analytics Endpoint](<m03-sql-analytics-endpoint/>) | Querying Lakehouse data with SQL. |
| 4 | [Python and PySpark](<m04-python-and-pyspark/>) | Python and PySpark examples in Fabric. |
| 5 | [Data Pipelines](<m05-data-pipelines/>) | Ingestion, orchestration, scheduling, and transformations. |
| 6 | [Notebooks for Data Engineering](<m06-notebooks-data-engineering/>) | Notebook and PySpark data engineering patterns. |
| 7 | [Power BI](<m07-power-bi/>) | Power BI material in the dedicated repository. |
| 8 | [Data Warehouse and T-SQL](<m08-data-warehouse-and-tsql/>) | Warehouse creation, ingestion, and T-SQL. |
| 9 | [Environments and Libraries](<m09-environments-and-libraries/>) | Environment setup, libraries, and validation. |
| 10 | [Eventhouse and KQL](<m10-eventhouse-and-kql/>) | KQL material in the dedicated repository. |
| 11 | [Real-Time Intelligence](<m11-real-time-intelligence/>) | Eventhouse, Real-Time hub, dashboards, and alerts. |
| 12 | [DevOps and CI/CD](<m12-devops-and-cicd/>) | Deployment pipelines and item references. |
| 13 | [Architecture Patterns](<m13-architecture-patterns/>) | Architecture examples such as Kappa with NYC Taxi data. |
| 14 | [Interview Preparation](<m14-interview-preparation/>) | Interview practice and technical examples. |
| 15 | [Practice Projects](<m15-practice-projects/>) | Exercises, questions, and course planning. |

## Chapter 1 — Fabric Foundations

This chapter introduces Microsoft Fabric and the way the platform brings data engineering, warehousing, real-time analytics, data science, and Power BI together. It sets the vocabulary and mental model you will use in every later chapter.

**In this chapter**

- [Introduction To Microsoft Fabric](<m01-fabric-foundations/00-introduction-to-microsoft-fabric.md>)
- [Microsoft Fabric Intro MCQs](<m01-fabric-foundations/01-microsoft-fabric-intro-mcqs.md>)
- [Demo](<m01-fabric-foundations/demo.md>)

**You will practice**

- Explain Fabric concepts and check your understanding with the knowledge check and demo.

## Chapter 2 — Lakehouse and Delta Lake

The Lakehouse is the foundation of most Fabric solutions. This chapter covers open table formats, Delta Lake, ACID operations, time travel, and schema evolution.

**In this chapter**

- [Open Table Formats](<m02-lakehouse-and-delta-lake/00-open-table-formats.md>)
- [Lakehouse](<m02-lakehouse-and-delta-lake/01-lakehouse.md>)
- [Delta Table Acid Operations](<m02-lakehouse-and-delta-lake/02-delta-table-acid-operations.md>)
- [Time Travel](<m02-lakehouse-and-delta-lake/03-time-travel.md>)
- [Delta Table Schema Evolution](<m02-lakehouse-and-delta-lake/04-delta-table-schema-evolution.md>)
- [Schema Evolution For Delta Tables](<m02-lakehouse-and-delta-lake/04-schema-evolution-for-delta-tables.ipynb>)
- [Archive: Create Delta Tables](<m02-lakehouse-and-delta-lake/archive/01-create-delta-tables.ipynb>)
- [Archive: Data Transformation Business Aggregates](<m02-lakehouse-and-delta-lake/archive/02-data-transformation-business-aggregates.ipynb>)

**You will practice**

- Work with Delta tables and see how schema changes and time travel behave in practice.

## Chapter 3 — SQL Analytics Endpoint

Every Lakehouse comes with a SQL analytics endpoint. This chapter shows how to query and consume Lakehouse data using SQL, visual queries, notebooks, and reports.

**In this chapter**

- [SQL Analytics Endpoint SQL Query](<m03-sql-analytics-endpoint/00-sql-analytics-endpoint-sql-query.md>)
- [SQL Analytics Endpoint Visual Query Examples](<m03-sql-analytics-endpoint/01-sql-analytics-endpoint-visual-query-examples.md>)
- [SQL Analytics Endpoint Notebook](<m03-sql-analytics-endpoint/02-sql-analytics-endpoint-notebook.ipynb>)
- [SQL Analytics Endpoint Report](<m03-sql-analytics-endpoint/04-sql-analytics-endpoint-report.md>)
- [Archive: SQL Analytics Endpoint SQL Query](<m03-sql-analytics-endpoint/archive/00-sql-analytics-endpoint-sql-query.ipynb>)

**You will practice**

- Query Lakehouse tables with SQL and build on them with visual queries and reports.

## Chapter 4 — Python and PySpark

Notebooks are where much of the hands-on work in Fabric happens. This chapter covers Python and PySpark examples, including custom modules and field encryption.

**In this chapter**

- [Chapter overview](<m04-python-and-pyspark/README.md>)
- [Import Custom Modules In Fabric](<m04-python-and-pyspark/import-custom-modules-in-fabric.ipynb>)
- [PySpark Field Encryption Decryption](<m04-python-and-pyspark/pyspark-field-encryption-decryption.ipynb>)

**You will practice**

- Run Python and PySpark code in Fabric notebooks and import your own modules.

## Chapter 5 — Data Pipelines

Data pipelines move and transform data on a schedule. This chapter covers ingestion, orchestration, control flow, scheduling, notifications, and transformations with pipelines and dataflows.

**In this chapter**

- [Lakehouse File To Lakehouse Delta Table Pipeline](<m05-data-pipelines/01-lakehouse-file-to-lakehouse-delta-table-pipeline.md>)
- [Pipeline From Github JSON To Lakehouse Delta Table](<m05-data-pipelines/02-01-pipeline-from-github-json-to-lakehouse-delta-table.md>)
- [Pipeline From Github CSV To Lakehouse Delta Table](<m05-data-pipelines/02-02-pipeline-from-github-csv-to-lakehouse-delta-table.md>)
- [Pipeline From SQL Database To Lakehouse Delta Table](<m05-data-pipelines/02-pipeline-from-sql-database-to-lakehouse-delta-table.md>)
- [Pipeline Load Multiple Sheets Of Excel](<m05-data-pipelines/03-pipeline-load-multiple-sheets-of-excel.md>)
- [Pipeline Load Excel Sheets Dynamically To Lakehouse](<m05-data-pipelines/04-pipeline-load-excel-sheets-dynamically-to-lakehouse.md>)
- [Pipeline Archive An Excel Workbook In A Lakehouse](<m05-data-pipelines/05-pipeline-archive-an-excel-workbook-in-a-lakehouse.md>)
- [Load If File Available](<m05-data-pipelines/06-load-if-file-available.md>)
- [Heterogeneous Files Routing With Switch](<m05-data-pipelines/07-heterogeneous-files-routing-with-switch.md>)
- [Pipeline To Incrementally Load Data](<m05-data-pipelines/08-pipeline-to-incrementally-load-data.md>)
- [Pipeline Scheduling And Triggers](<m05-data-pipelines/09-pipeline-scheduling-and-triggers.md>)
- [Pipeline Execute Pipeline Activity](<m05-data-pipelines/10-pipeline-execute-pipeline-activity.md>)
- [Pipeline Load Data From API To Lakehouse Table](<m05-data-pipelines/11-pipeline-load-data-from-api-to-lakehouse-table.md>)
- [Pipeline Office 365 Mail Notifications](<m05-data-pipelines/12-pipeline-office-365-mail-notifications.md>)
- [Pipeline Fail Activity](<m05-data-pipelines/13-pipeline-fail-activity.md>)
- [Pipeline Monitor File Arrival Using Until Loop](<m05-data-pipelines/14-pipeline-monitor-file-arrival-using-until-loop.md>)
- [Archive: Pipeline Branch Files Using Switch](<m05-data-pipelines/archive/07-pipeline-branch-files-using-switch.md>)
- [Archive: Pipeline Load Data From Salce Force To Datalake](<m05-data-pipelines/archive/12-pipeline-load-data-from-salce-force-to-datalake.md>)
- [Archive: Pipeline Delete Outlook Teams Activity](<m05-data-pipelines/archive/13-pipeline-delete-outlook-teams-activity.md>)
- [Archive: Create Dataflow Equal To SQL Query](<m05-data-pipelines/archive/17-create-dataflow-equal-to-sql-query.md>)
- [Archive: Replicate Data Flows Logic In Copy Activity](<m05-data-pipelines/archive/18-replicate-data-flows-logic-in-copy-activity.md>)
- [Archive: Split Transformation](<m05-data-pipelines/archive/19-split-transformation.md>)
- [Archive: Union Transformation](<m05-data-pipelines/archive/21-union-transformation.md>)
- [Archive: Derived Column Transformation](<m05-data-pipelines/archive/22-derived-column-transformation.md>)
- [Archive: Transformations In Stored Procedure](<m05-data-pipelines/archive/24-1-transformations-in-stored-procedure.md>)
- [Archive: Transformations In Stored Procedure](<m05-data-pipelines/archive/24-2-transformations-in-stored-procedure.md>)
- [Archive: Transformation In PySpark Notebook](<m05-data-pipelines/archive/25-00-transformation-in-pyspark-notebook.ipynb>)
- [Archive: Transformation In PySpark Notebook](<m05-data-pipelines/archive/25-01-transformation-in-pyspark-notebook.md>)
- [Archive: Metadata Configuration](<m05-data-pipelines/archive/metadata-configuration.ipynb>)

**You will practice**

- Build pipelines that load, transform, schedule, and monitor data movement into the Lakehouse.

## Chapter 6 — Notebooks for Data Engineering

This chapter is a hands-on notebook workout: reading CSV, JSON, XML, and Parquet files, applying Bronze-to-Silver transformations, and using PySpark functions, identity columns, materialized lake views, and table maintenance.

**In this chapter**

- [Notebook Utils](<m06-notebooks-data-engineering/00-notebook-utils.ipynb>)
- [Read CSV File](<m06-notebooks-data-engineering/01-read-csv-file.ipynb>)
- [Read JSON File](<m06-notebooks-data-engineering/02-read-json-file.ipynb>)
- [Read XML File](<m06-notebooks-data-engineering/03-read-xml-file.ipynb>)
- [Read Parquet File](<m06-notebooks-data-engineering/04-read-parquet-file.ipynb>)
- [Read Bronze Layer Apply Transformation And Write Into Silver Layer](<m06-notebooks-data-engineering/05-read-bronze-layer-apply-transformation-and-write-into-silver-layer.ipynb>)
- [Read Bronze Layer Apply Transformation And Write Into Silver Layer2](<m06-notebooks-data-engineering/06-read-bronze-layer-apply-transformation-and-write-into-silver-layer2.ipynb>)
- [More Used Functions](<m06-notebooks-data-engineering/07-more-used-functions.ipynb>)
- [Partition Pruning](<m06-notebooks-data-engineering/08-partition-pruning.md>)
- [Generated Columns For Delta Tables](<m06-notebooks-data-engineering/09-01-generated-columns-for-delta-tables.ipynb>)
- [Identity Columns](<m06-notebooks-data-engineering/09-02-identity-columns.ipynb>)
- [Serial Notebook Session Tag](<m06-notebooks-data-engineering/10-serial-notebook-session-tag.md>)
- [Materialized Lake Views](<m06-notebooks-data-engineering/11-materialized-lake-views.md>)
- [Optimize](<m06-notebooks-data-engineering/12-01-optimize.ipynb>)
- [On Checkpoint Only Auto Compaction](<m06-notebooks-data-engineering/12-02-on-checkpoint-only-auto-compaction.ipynb>)
- [Performance Tunning Optimize Write](<m06-notebooks-data-engineering/12-02-performance-tunning-optimize-write.ipynb>)
- [Performance Tunning Adaptive Target File Size](<m06-notebooks-data-engineering/12-03-performance-tunning-adaptive-target-file-size.ipynb>)
- [V Order](<m06-notebooks-data-engineering/12-04-v-order.ipynb>)
- [Z Order](<m06-notebooks-data-engineering/12-05-z-order.ipynb>)
- [Liquid Clustering](<m06-notebooks-data-engineering/12-06-liquid-clustering.ipynb>)
- [Vacuum](<m06-notebooks-data-engineering/12-07-vacuum.ipynb>)
- [Delta Table Streaming](<m06-notebooks-data-engineering/13-delta-table-streaming.ipynb>)
- [Streaming Failure And Checkpoint Recovery](<m06-notebooks-data-engineering/14-streaming-failure-and-checkpoint-recovery.ipynb>)
- [Streaming Duplicates And Deduplication](<m06-notebooks-data-engineering/15-streaming-duplicates-and-deduplication.ipynb>)
- [Delta Streaming Update And Delete](<m06-notebooks-data-engineering/16-delta-streaming-update-and-delete.ipynb>)
- [Delta Change Data Feed Cdf](<m06-notebooks-data-engineering/17-delta-change-data-feed-cdf.ipynb>)
- [Streaming Foreach Batch With Merge](<m06-notebooks-data-engineering/18-streaming-foreach-batch-with-merge.ipynb>)
- [Archive: More Used Functions](<m06-notebooks-data-engineering/archive/07-more-used-functions.md>)
- [Archive: Delta Table Streaming](<m06-notebooks-data-engineering/archive/13-delta-table-streaming.ipynb>)
- [Lab Data: Bronze To Silver](<m06-notebooks-data-engineering/lab-data/01-bronze-to-silver.ipynb>)
- [Lab Data: Silver To Gold](<m06-notebooks-data-engineering/lab-data/02-silver-to-gold.ipynb>)
- [Lab Data: Create Mlv](<m06-notebooks-data-engineering/lab-data/create-mlv.ipynb>)

**You will practice**

- Read files with PySpark, transform Bronze data into Silver tables, and maintain Delta tables.

## Chapter 7 — Power BI

Power BI is how Fabric data reaches business users. The full Power BI material for this course lives in the dedicated [rritec/POWERBI](https://github.com/rritec/POWERBI) repository; start with the overview in this chapter, then continue there.

**In this chapter**

- [Chapter overview](<m07-power-bi/README.md>)

**You will practice**

- Connect the data you built in earlier chapters to Power BI reporting.

## Chapter 8 — Data Warehouse and T-SQL

The Fabric Data Warehouse gives you a T-SQL-first analytics store. This chapter covers warehouse creation, ingestion, table creation and cloning, stored procedures, visual queries, and access control.

**In this chapter**

- [Create Data Warehouse](<m08-data-warehouse-and-tsql/00-create-data-warehouse.md>)
- [Ingest Data Into A Warehouse Using Data Pipeline](<m08-data-warehouse-and-tsql/01-ingest-data-into-a-warehouse-using-data-pipeline.md>)
- [Create Tables With T SQL In A Warehouse](<m08-data-warehouse-and-tsql/02-create-tables-with-t-sql-in-a-warehouse.md>)
- [Clone A Table With T SQL In A Warehouse](<m08-data-warehouse-and-tsql/03-clone-a-table-with-t-sql-in-a-warehouse.md>)
- [Transform Data With A Stored Procedure In A Warehouse](<m08-data-warehouse-and-tsql/04-transform-data-with-a-stored-procedure-in-a-warehouse.md>)
- [Create A Query With The Visual Query Builder In A Warehouse](<m08-data-warehouse-and-tsql/05-create-a-query-with-the-visual-query-builder-in-a-warehouse.md>)
- [Warehouse Schema Level Access Control](<m08-data-warehouse-and-tsql/06-warehouse-schema-level-access-control.md>)
- [Identity Column](<m08-data-warehouse-and-tsql/07-identity-column.md>)

**You will practice**

- Create warehouse tables with T-SQL, transform data with stored procedures, and control access.

## Chapter 9 — Environments and Libraries

Consistent environments make notebook work repeatable. This chapter covers Fabric environments, custom and external libraries, and pipeline validation resources.

**In this chapter**

- [Chapter overview](<m09-environments-and-libraries/README.md>)
- [Fabric Environment Resources Guide](<m09-environments-and-libraries/fabric-environment-resources-guide.ipynb>)
- [Fabric Mimesis External Library Guide](<m09-environments-and-libraries/fabric-mimesis-external-library-guide.ipynb>)
- [Fabric Pipeline Validator V3](<m09-environments-and-libraries/fabric-pipeline-validator-v3.ipynb>)
- [Microsoft Fabric Custom Library Guide](<m09-environments-and-libraries/microsoft-fabric-custom-library-guide.ipynb>)

**You will practice**

- Set up environments and libraries so your notebooks run the same way every time.

## Chapter 10 — Eventhouse and KQL

Eventhouse and KQL are Fabric's tools for time-series and event data. The KQL material for this course lives in the dedicated [rritec/Azure-Data-Explorer](https://github.com/rritec/Azure-Data-Explorer) repository; read the overview here, then continue with Chapter 11 for real-time intelligence in Fabric.

**In this chapter**

- [Chapter overview](<m10-eventhouse-and-kql/README.md>)

**You will practice**

- Understand where Eventhouse and KQL fit before building real-time solutions in Chapter 11.

## Chapter 11 — Real-Time Intelligence

Real-Time Intelligence turns streaming events into live insight. This chapter covers Eventhouse setup, the Real-Time hub, KQL database transformations, materialized views, dashboards, reports, and alerts.

**In this chapter**

- [Set Up Eventhouse](<m11-real-time-intelligence/01-set-up-eventhouse.md>)
- [Get Data In The Real Time Hub](<m11-real-time-intelligence/02-get-data-in-the-real-time-hub.md>)
- [Transform Data In A KQL Database Bronze And Silver](<m11-real-time-intelligence/03-transform-data-in-a-kql-database-bronze-and-silver.md>)
- [Create A Materialized View Gold Layer](<m11-real-time-intelligence/04-create-a-materialized-view-gold-layer.md>)
- [Create A Real Time Dashboard](<m11-real-time-intelligence/05-create-a-real-time-dashboard.md>)
- [Create A Power BI Report](<m11-real-time-intelligence/06-create-a-power-bi-report.md>)
- [Set An Alert On Your Event Stream](<m11-real-time-intelligence/07-set-an-alert-on-your-event-stream.md>)

**You will practice**

- Ingest events, transform them through Bronze, Silver, and Gold layers, and alert on them.

## Chapter 12 — DevOps and CI/CD

Professional Fabric work needs repeatable deployment. This chapter covers deployment planning, deployment pipelines, and item reference variables.

**In this chapter**

- [Deployment Pipelines](<m12-devops-and-cicd/01-deployment-pipelines.md>)
- [Item Reference Variable Type](<m12-devops-and-cicd/02-item-reference-variable-type.md>)
- [Deployment Plan](<m12-devops-and-cicd/deployment-plan.md>)

**You will practice**

- Plan deployments and move Fabric items between stages with deployment pipelines.

## Chapter 13 — Architecture Patterns

Good architecture ties the platform together. This chapter walks through architecture patterns, including a Kappa architecture demo with NYC Taxi data.

**In this chapter**

- [Chapter overview](<m13-architecture-patterns/README.md>)
- [Kappa Architecture Demo NYC Taxi](<m13-architecture-patterns/kappa-architecture-demo-nyc-taxi.ipynb>)

**You will practice**

- Reason about end-to-end Fabric architecture and apply a streaming-first pattern.

## Chapter 14 — Interview Preparation

This chapter collects interview practice and technical examples, from getting the latest transaction to mapping pipeline names, activities, and Spark pools.

**In this chapter**

- [AI Test](<m14-interview-preparation/ai-test.md>)
- [Getting The Latest Transaction](<m14-interview-preparation/getting-the-latest-transaction.ipynb>)
- [Mapping Among Pipeline Name Activity Spark Pool](<m14-interview-preparation/mapping-among-pipeline-name-activity-spark-pool.md>)
- [Parent Child Pipelines Mapping In ADF](<m14-interview-preparation/parent-child-pipelines-mapping-in-adf.md>)
- [PySpark](<m14-interview-preparation/pyspark.md>)
- [Reading JSON And Getting Latest Seat Num Per Booking](<m14-interview-preparation/reading-json-and-getting-latest-seat-num-per-booking.ipynb>)

**You will practice**

- Practice explaining Fabric and data engineering concepts clearly, as you would to a hiring team or a customer.

## Chapter 15 — Practice Projects

The final chapter is for practice: exercises, questions, and project-style work that combines what you learned across the course.

**In this chapter**

- [Interview Questions: Questions](<m15-practice-projects/interview-questions/01-questions.md>)
- [Miscellaneous: Load Files Into One Lake Table](<m15-practice-projects/miscellaneous/01-load-files-into-one-lake-table.md>)
- [Miscellaneous: Combine Two Bronze Tables And Load Into Silver Lake](<m15-practice-projects/miscellaneous/02-combine-two-bronze-tables-and-load-into-silver-lake.md>)
- [Miscellaneous: Data Analytics Solutions](<m15-practice-projects/miscellaneous/data-analytics-solutions.md>)
- [Poster](<m15-practice-projects/poster.md>)
- [Task List](<m15-practice-projects/task-list.md>)

**You will practice**

- Load files into OneLake tables, combine Bronze tables into a Silver lake, and work through data analytics solutions.

## Appendix A — Archived modules

These modules are kept for reference under `archive/` and are not part of the current chapter sequence.

### [Data Science (archived)](<archive/m12-data-science/>)

- [Chapter overview](<archive/m12-data-science/README.md>)
- [M12 Data Science: Data Overload To Instant Insights](<archive/m12-data-science/data-overload-to-instant-insights.ipynb>)
- [M12 Data Science: Test](<archive/m12-data-science/test.md>)

### [AI and Data Agents (archived)](<archive/m13-ai-and-data-agents/>)

- [Chapter overview](<archive/m13-ai-and-data-agents/README.md>)
- [M13 Ai And Data Agents: AI Tools In Microsoft Fabric Data Wrangler](<archive/m13-ai-and-data-agents/ai-tools-in-microsoft-fabric-data-wrangler.md>)

## Appendix B — Resources

- [lab-data/](<lab-data/>) — sample CSV, JSON, XML, TXT, Excel, and Parquet files used by the exercises.
- [setup-notebooks/](<setup-notebooks/>) — setup notebooks for your Fabric workspace.
- [ai-skills/](<ai-skills/>) — a separate Microsoft Fabric AI skills collection, including its own documentation and plugin files.
- [recap.md](<recap.md>) and [weeklyplan.md](<weeklyplan.md>) — recap and weekly planning material.

## Appendix C — Related repositories

- [rritec/POWERBI](https://github.com/rritec/POWERBI) — full Power BI material.
- [rritec/Azure-Data-Explorer](https://github.com/rritec/Azure-Data-Explorer) — KQL and Azure Data Explorer material.
- [rritec/Azure-Cloud-Data-Engineering](https://github.com/rritec/Azure-Cloud-Data-Engineering) — Azure cloud data engineering material.

## Prerequisites

- A Microsoft Fabric-enabled account and permission to use the relevant Fabric workloads. Access, capacity, and feature availability can vary by tenant and region.
- A modern web browser. Some notebooks and hands-on labs require an accessible Fabric workspace.
- No prior Fabric experience is needed to begin with Chapter 1.
- Use permitted sample data only. Do not commit credentials, tokens, private data, or other secrets to source control.

## Instructor

**RamReddy Myla** works in Data Engineering, Cloud Data Platforms, AI, and Technical Education, with a focus on Microsoft Fabric, Azure Data Engineering, Databricks, Snowflake, and Modern Data Architecture. Connect on [LinkedIn](https://www.linkedin.com/in/mylaramreddy/) and the [Microsoft Fabric Community](https://community.fabric.microsoft.com/users/dwramreddy/1298871).
🏅 Microsoft Certified: Fabric Data Engineer Associate — renewed Dec 2026, valid till Dec 2027 · Credential ID: E7E19762AF990E98 · Verify: https://www.linkedin.com/in/mylaramreddy/


## How to enroll

Start with the first 15 lessons free at https://datahexa.com/course/microsoft-fabric/ , then choose how you learn: Self-paced $250 (180 days) · Self-guided $500 · Instructor-led $600 (60 days, join anytime, no prerequisites). You can also join the free Saturday workshop (9:00–10:00 AM EST / 7:30–8:30 PM IST, from Jan 2, 2027): https://forms.gle/TK6xKtEGJqa4q6bz8

## Contributing

Contributions are welcome — see [CONTRIBUTING.md](<CONTRIBUTING.md>).

## License

This repository is licensed under the MIT License — see [LICENSE](<LICENSE>).

## Help and resources

- [Microsoft Fabric documentation](https://learn.microsoft.com/fabric/)
- [Microsoft Fabric community](https://community.fabric.microsoft.com/)
- [Repository issues](https://github.com/rritec/Microsoft-Fabric/issues)
