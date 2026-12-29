# Microsoft Fabric Course

![Course Badge](https://img.shields.io/badge/course-Microsoft%20Fabric-blue)

A practical collection of Microsoft Fabric tutorials, notebooks, data files, and examples, organized into modules m01-m15.

Hands-on Microsoft Fabric labs, notebooks, and walkthroughs from RR ITEC's Forward Deployed Engineer (FDE) training, taught by RamReddy Myla. New lesson daily on YouTube, 200+ videos and growing.

**Start free:**
- 🎬 First 15 lessons free: https://datahexa.com/course/microsoft-fabric/
- 🛠️ Free Hands-On Workshop — every Saturday 9:00–10:00 AM EST / 7:30–8:30 PM IST, from Jan 2, 2027. Register free: https://forms.gle/TK6xKtEGJqa4q6bz8
- 📺 Daily Fabric lessons: [YouTube @RRITEC](https://www.youtube.com/@RRITEC)

**Choose how you learn:** Self-paced $250 (180 days) · Self-guided $500 · Instructor-led $600 (60 days, join anytime, no prerequisites)
Details: https://datahexa.com/course/microsoft-fabric/

⭐ Star this repo to follow new labs. Questions? Open an issue or join the Saturday workshop.

## Start here

1. Start with [m01-fabric-foundations](<m01-fabric-foundations/>).
2. The first 15 lessons are free on [DataHexa](https://datahexa.com/course/microsoft-fabric/).
3. Follow the modules in order, m01-m15.
4. [lab-data/](<lab-data/>) has the sample files used by the exercises, and [setup-notebooks/](<setup-notebooks/>) has the setup notebooks.

## How the course is organized

Modules are numbered m01-m15. Open a module folder to find its Markdown walkthroughs, notebooks, and supporting files.


### Course modules

#### [m01-fabric-foundations](<m01-fabric-foundations/>)

Introduction to Fabric concepts, plus a knowledge check and demo:

- [00-introduction-to-microsoft-fabric.md](<m01-fabric-foundations/00-introduction-to-microsoft-fabric.md>)
- [demo.md](<m01-fabric-foundations/demo.md>)
- [01-microsoft-fabric-intro-mc-qs.md](<m01-fabric-foundations/01-microsoft-fabric-intro-mc-qs.md>)

#### [m02-lakehouse-and-delta-lake](<m02-lakehouse-and-delta-lake/>)

Lakehouse, Delta tables, table formats, and schema evolution:

- [00-open-table-formats.md](<m02-lakehouse-and-delta-lake/00-open-table-formats.md>)
- [01-lakehouse.md](<m02-lakehouse-and-delta-lake/01-lakehouse.md>)
- [02-delta-table-acid-operations.md](<m02-lakehouse-and-delta-lake/02-delta-table-acid-operations.md>)
- [03-time-travel.md](<m02-lakehouse-and-delta-lake/03-time-travel.md>)
- [04-delta-table-schema-evolution.md](<m02-lakehouse-and-delta-lake/04-delta-table-schema-evolution.md>)
- [04-schema-evolution-for-delta-tables.ipynb](<m02-lakehouse-and-delta-lake/04-schema-evolution-for-delta-tables.ipynb>)
- `Archive/` contains archived notebooks.

#### [m03-sql-analytics-endpoint](<m03-sql-analytics-endpoint/>)

Query and consume Lakehouse data using the SQL analytics endpoint:

- [00-sql-analytics-endpoint-sql-query.md](<m03-sql-analytics-endpoint/00-sql-analytics-endpoint-sql-query.md>)
- [01-sql-analytics-endpoint-visual-query-examples.md](<m03-sql-analytics-endpoint/01-sql-analytics-endpoint-visual-query-examples.md>)
- [02-sql-analytics-endpoint-notebook.ipynb](<m03-sql-analytics-endpoint/02-sql-analytics-endpoint-notebook.ipynb>)
- [04-sql-analytics-endpoint-report.md](<m03-sql-analytics-endpoint/04-sql-analytics-endpoint-report.md>)
- `archive/` contains an archived notebook.

#### [m04-python-and-pyspark](<m04-python-and-pyspark/>)

Python and PySpark examples, including custom modules and field encryption:

- [first-module.py](<m04-python-and-pyspark/first-module.py>)
- [import-custom-modules-in-fabric.ipynb](<m04-python-and-pyspark/import-custom-modules-in-fabric.ipynb>)
- [py-spark-field-encryption-decryption.ipynb](<m04-python-and-pyspark/py-spark-field-encryption-decryption.ipynb>)
- [readme.md](<m04-python-and-pyspark/README.md>)

#### [m05-data-pipelines](<m05-data-pipelines/>)

Pipeline ingestion, orchestration, scheduling, control flow, and transformations:

- [01-lakehouse-file-to-lakehouse-delta-table-pipeline.md](<m05-data-pipelines/01-lakehouse-file-to-lakehouse-delta-table-pipeline.md>)
    - additional columns
    - Lakehouse artifact connection
    - wildcard file path
    - list of files
    - Overwrite
    - Upsert
- [02-pipeline-from-sql-database-to-lakehouse-delta-table.md](<m05-data-pipelines/02-pipeline-from-sql-database-to-lakehouse-delta-table.md>)
- [03-pipeline-load-multiple-sheets-of-excel.md](<m05-data-pipelines/03-pipeline-load-multiple-sheets-of-excel.md>)
- [04-pipeline-load-excel-sheets-dynamically-to-lakehouse.md](<m05-data-pipelines/04-pipeline-load-excel-sheets-dynamically-to-lakehouse.md>)
- [05. Pipe Export_EMP_to_Lakehouse_Pipeline.md](<m05-data-pipelines/05. Pipe Export_EMP_to_Lakehouse_Pipeline.md>)
- [06. pipe_Load_file_if_available.md](<m05-data-pipelines/06. pipe_Load_file_if_available.md>)
- [07-pipeline-branch-files-using-switch.md](<m05-data-pipelines/07-pipeline-branch-files-using-switch.md>)
- [08-pipeline-to-incrementally-load-data.md](<m05-data-pipelines/08-pipeline-to-incrementally-load-data.md>)
- [09-pipeline-scheduling-and-triggers.md](<m05-data-pipelines/09-pipeline-scheduling-and-triggers.md>)
- [10-pipeline-execute-pipeline-activity.md](<m05-data-pipelines/10-pipeline-execute-pipeline-activity.md>)
- [11-pipeline-load-data-from-api-to-lakehouse-table.md](<m05-data-pipelines/11-pipeline-load-data-from-api-to-lakehouse-table.md>)
- [12. Pipe Mail or Teams Notifications.md](<m05-data-pipelines/12. Pipe Mail or Teams Notifications.md>)
- [13-pipeline-delete-outlook-teams-activity.md](<m05-data-pipelines/13-pipeline-delete-outlook-teams-activity.md>)
- [14. Pipe_Fail_Activity.md](<m05-data-pipelines/14. Pipe_Fail_Activity.md>)
- [15. Pipe_Monitor File Arrival Using Until Loop.md](<m05-data-pipelines/15. Pipe_Monitor File Arrival Using Until Loop.md>)
- [17-create-dataflow-equal-to-sql-query.md](<m05-data-pipelines/17-create-dataflow-equal-to-sql-query.md>)
- [18-replicate-data-flows-logic-in-copy-activity.md](<m05-data-pipelines/18-replicate-data-flows-logic-in-copy-activity.md>)
- [19-split-transformation.md](<m05-data-pipelines/19-split-transformation.md>)
- [21-union-transformation.md](<m05-data-pipelines/21-union-transformation.md>)
- [22-derived-column-transformation.md](<m05-data-pipelines/22-derived-column-transformation.md>)
- [24-1-transformations-in-stored-procedure.md](<m05-data-pipelines/24-1-transformations-in-stored-procedure.md>)
- [24-2-transformations-in-stored-procedure.md](<m05-data-pipelines/24-2-transformations-in-stored-procedure.md>)
- [25-00-transformation-in-pyspark-notebook.ipynb](<m05-data-pipelines/25-00-transformation-in-pyspark-notebook.ipynb>)
- [25-01-transformation-in-pyspark-notebook.md](<m05-data-pipelines/25-01-transformation-in-pyspark-notebook.md>)
- Supporting files: [master-ingestion-pipeline.json](<m05-data-pipelines/master-ingestion-pipeline.json>), [metadata-configuration.ipynb](<m05-data-pipelines/metadata-configuration.ipynb>), and `archive/`.

#### [m06-notebooks-data-engineering](<m06-notebooks-data-engineering/>)

Notebook and PySpark data engineering examples:

- [00-notebook-utils.ipynb](<m06-notebooks-data-engineering/00-notebook-utils.ipynb>)
- [01-read-csv-file.ipynb](<m06-notebooks-data-engineering/01-read-csv-file.ipynb>)
- [02-read-json-file.ipynb](<m06-notebooks-data-engineering/02-read-json-file.ipynb>)
- [03-read-xml-file.ipynb](<m06-notebooks-data-engineering/03-read-xml-file.ipynb>)
- [04-read-parquet-file.ipynb](<m06-notebooks-data-engineering/04-read-parquet-file.ipynb>)
- [05-read-bronze-layer-apply-transformation-and-write-into-silver-layer.ipynb](<m06-notebooks-data-engineering/05-read-bronze-layer-apply-transformation-and-write-into-silver-layer.ipynb>)
- [06-read-bronze-layer-apply-transformation-and-write-into-silver-layer2.ipynb](<m06-notebooks-data-engineering/06-read-bronze-layer-apply-transformation-and-write-into-silver-layer2.ipynb>)
- [07-more-used-functions.ipynb](<m06-notebooks-data-engineering/07-more-used-functions.ipynb>)
- [08-partition-pruning.md](<m06-notebooks-data-engineering/08-partition-pruning.md>)
- [PySpark_09_Identity_columns.ipynb](<m06-notebooks-data-engineering/PySpark_09_Identity_columns.ipynb>)
- [10-serial-notebook-session-tag.md](<m06-notebooks-data-engineering/10-serial-notebook-session-tag.md>)
- [11-materialized-lake-views.md](<m06-notebooks-data-engineering/11-materialized-lake-views.md>)
- [PySpark_12_VACUUM_OPTIMIZE_Liquid_Clustering.md](<m06-notebooks-data-engineering/PySpark_12_VACUUM_OPTIMIZE_Liquid_Clustering.md>)
- `archive/` contains an archived version of a PySpark functions lesson.

#### [m07-power-bi](<m07-power-bi/>)

Full Power BI material is in the [rritec/POWERBI](https://github.com/rritec/POWERBI) repository.

- [readme.md](<m07-power-bi/README.md>)

#### [m08-data-warehouse-and-tsql](<m08-data-warehouse-and-tsql/>)

Warehouse creation, ingestion, T-SQL, transformations, query building, and access control:

- [00-create-data-warehouse.md](<m08-data-warehouse-and-tsql/00-create-data-warehouse.md>)
- [01-ingest-data-into-a-warehouse-using-data-pipeline.md](<m08-data-warehouse-and-tsql/01-ingest-data-into-a-warehouse-using-data-pipeline.md>)
- [02-create-tables-with-t-sql-in-a-warehouse.md](<m08-data-warehouse-and-tsql/02-create-tables-with-t-sql-in-a-warehouse.md>)
- [03-clone-a-table-with-t-sql-in-a-warehouse.md](<m08-data-warehouse-and-tsql/03-clone-a-table-with-t-sql-in-a-warehouse.md>)
- [04-transform-data-with-a-stored-procedure-in-a-warehouse.md](<m08-data-warehouse-and-tsql/04-transform-data-with-a-stored-procedure-in-a-warehouse.md>)
- [05-create-a-query-with-the-visual-query-builder-in-a-warehouse.md](<m08-data-warehouse-and-tsql/05-create-a-query-with-the-visual-query-builder-in-a-warehouse.md>)
- [06-warehouse-schema-level-access-control.md](<m08-data-warehouse-and-tsql/06-warehouse-schema-level-access-control.md>)
- [07-identity-column.md](<m08-data-warehouse-and-tsql/07-identity-column.md>)

#### [m09-environments-and-libraries](<m09-environments-and-libraries/>)

Environment setup, libraries, and pipeline validation resources:

- [fabric-environment-resources-guide.ipynb](<m09-environments-and-libraries/fabric-environment-resources-guide.ipynb>)
- [fabric-mimesis-external-library-guide.ipynb](<m09-environments-and-libraries/fabric-mimesis-external-library-guide.ipynb>)
- [fabric-pipeline-validator-v3.ipynb](<m09-environments-and-libraries/fabric-pipeline-validator-v3.ipynb>)
- [microsoft-fabric-custom-library-guide.ipynb](<m09-environments-and-libraries/microsoft-fabric-custom-library-guide.ipynb>)
- Supporting files: [config.yml](<m09-environments-and-libraries/config.yml>), [helpers.py](<m09-environments-and-libraries/helpers.py>), [lookup.csv](<m09-environments-and-libraries/lookup.csv>), [pipeline-validator.py](<m09-environments-and-libraries/pipeline-validator.py>), [readme.md](<m09-environments-and-libraries/README.md>), [sales-summary.sql](<m09-environments-and-libraries/sales-summary.sql>), and [schema.json](<m09-environments-and-libraries/schema.json>).

#### [m10-eventhouse-and-kql](<m10-eventhouse-and-kql/>)

KQL material is in the [rritec/Azure-Data-Explorer](https://github.com/rritec/Azure-Data-Explorer) repository.

- [readme.md](<m10-eventhouse-and-kql/README.md>)

#### [m11-real-time-intelligence](<m11-real-time-intelligence/>)

Eventhouse, Real-Time hub, KQL database transformations, dashboards, reports, and alerts:

- [01-set-up-eventhouse.md](<m11-real-time-intelligence/01-set-up-eventhouse.md>)
- [02-get-data-in-the-real-time-hub.md](<m11-real-time-intelligence/02-get-data-in-the-real-time-hub.md>)
- [03-transform-data-in-a-kql-database-bronze-and-silver.md](<m11-real-time-intelligence/03-transform-data-in-a-kql-database-bronze-and-silver.md>)
- [04-create-a-materialized-view-gold-layer.md](<m11-real-time-intelligence/04-create-a-materialized-view-gold-layer.md>)
- [05-create-a-real-time-dashboard.md](<m11-real-time-intelligence/05-create-a-real-time-dashboard.md>)
- [06-create-a-power-bi-report.md](<m11-real-time-intelligence/06-create-a-power-bi-report.md>)
- [07-set-an-alert-on-your-event-stream.md](<m11-real-time-intelligence/07-set-an-alert-on-your-event-stream.md>)

#### [m12-devops-and-cicd](<m12-devops-and-cicd/>)

Deployment planning and deployment pipeline material:

- [01-deployment-pipelines.md](<m12-devops-and-cicd/01-deployment-pipelines.md>)
- [02-item-reference-variable-type.md](<m12-devops-and-cicd/02-item-reference-variable-type.md>)
- [deployment-plan.md](<m12-devops-and-cicd/deployment-plan.md>)
- Supporting images are stored in this folder and in `media/`.

#### [m13-architecture-patterns](<m13-architecture-patterns/>)

- [kappa-architecture-demo-nyc-taxi.ipynb](<m13-architecture-patterns/kappa-architecture-demo-nyc-taxi.ipynb>)
- [readme.md](<m13-architecture-patterns/README.md>)

#### [m14-interview-preparation](<m14-interview-preparation/>)

Interview practice and technical examples:

- [getting-the-latest-transaction.ipynb](<m14-interview-preparation/getting-the-latest-transaction.ipynb>)
- [mapping-among-pipeline-name-activity-spark-pool.md](<m14-interview-preparation/mapping-among-pipeline-name-activity-spark-pool.md>)
- [parent-child-pipelines-mapping-in-adf.md](<m14-interview-preparation/parent-child-pipelines-mapping-in-adf.md>)
- [py-spark.md](<m14-interview-preparation/py-spark.md>)
- [reading-json-and-getting-latest-seat-num-per-booking.ipynb](<m14-interview-preparation/reading-json-and-getting-latest-seat-num-per-booking.ipynb>)
- [ai-test.md](<m14-interview-preparation/ai-test.md>)

#### [m15-practice-projects](<m15-practice-projects/>)

Miscellaneous exercises, questions, and course planning:

- [IQ/01-questions.md](<m15-practice-projects/interview-questions/01-questions.md>)
- [Misc/01-load-files-into-one-lake-table.md](<m15-practice-projects/miscellaneous/01-load-files-into-one-lake-table.md>)
- [Misc/02-combine-two-bronze-tables-and-load-into-silver-lake.md](<m15-practice-projects/miscellaneous/02-combine-two-bronze-tables-and-load-into-silver-lake.md>)
- [Misc/data-analytics-solutions.md](<m15-practice-projects/miscellaneous/data-analytics-solutions.md>)
- [poster.md](<m15-practice-projects/poster.md>)
- [task-list.md](<m15-practice-projects/task-list.md>)

### Archived modules

Archived modules are kept for reference under `archive/`:

#### [archive/m12-data-science](<archive/m12-data-science/>)

- [data-overload-to-instant-insights.ipynb](<archive/m12-data-science/data-overload-to-instant-insights.ipynb>)
- [test.md](<archive/m12-data-science/test.md>)

#### [archive/m13-ai-and-data-agents](<archive/m13-ai-and-data-agents/>)

- [ai-tools-in-microsoft-fabric-data-wrangler.md](<archive/m13-ai-and-data-agents/ai-tools-in-microsoft-fabric-data-wrangler.md>)

### Other repository resources

Supporting material:

- **[`lab-data/`](<lab-data/>)** — sample CSV, JSON, XML, TXT, Excel, and Parquet files used by exercises, with `dev/`, `test/`, `prod/`, and `media/` subfolders.
- **[`setup-notebooks/`](<notebooks/>)** — [01-init-setup.ipynb](<notebooks/01-init-setup.ipynb>), [02-actual-code.ipynb](<notebooks/02-actual-code.ipynb>), [03-add-source-data.ipynb](<notebooks/03-add-source-data.ipynb>), and [test.md](<notebooks/test.md>).
- **[`recap.md`](recap.md)** and **[`weeklyplan.md`](weeklyplan.md)** — recap and weekly planning material.
- **[`ai-skills/`](<skills/>)** — a separate Microsoft Fabric AI skills collection, including its own documentation and plugin files. It is not a numbered course module.
- **[`CONTRIBUTING.md`](CONTRIBUTING.md)** and **[`LICENSE`](LICENSE)** — repository contribution guidance and license.

> ## Suggested learning progression

Follow the modules in order:

1. Start with [m01-fabric-foundations](<m01-fabric-foundations/>).
2. Learn Lakehouse and Delta concepts in [m02-lakehouse-and-delta-lake](<m02-lakehouse-and-delta-lake/>), then explore [m03-sql-analytics-endpoint](<m03-sql-analytics-endpoint/>) and [m04-python-and-pyspark](<m04-python-and-pyspark/>).
3. Practice ingestion and orchestration with [m05-data-pipelines](<m05-data-pipelines/>).
4. Continue with [m06-notebooks-data-engineering](<m06-notebooks-data-engineering/>) for notebook-based data engineering.
5. Explore [m08-data-warehouse-and-tsql](<m08-data-warehouse-and-tsql/>) for Warehouse and T-SQL examples, alongside [m07-power-bi](<m07-power-bi/>).
6. Study event-based analytics in [m10-eventhouse-and-kql](<m10-eventhouse-and-kql/>) and [m11-real-time-intelligence](<m11-real-time-intelligence/>).
7. Review deployment examples in [m12-devops-and-cicd](<m12-devops-and-cicd/>), architecture examples in [m13-architecture-patterns](<m13-architecture-patterns/>), and practice material in [m14-interview-preparation](<m14-interview-preparation/>) and [m15-practice-projects](<m15-practice-projects/>).

The repository currently has different levels of coverage in different areas. Use each module's included README or lesson files for its actual instructions; topics without a corresponding file are not represented as completed lessons here.

## Prerequisites

- A Microsoft Fabric-enabled account and permission to use the relevant Fabric workloads. Access, capacity, and tenant settings depend on your organization.
- A modern web browser. Some notebooks and hands-on labs require an accessible Fabric workspace.
- No prior Fabric experience is needed to begin with the introduction. Familiarity with SQL, Python, data analytics, or Power BI will help with the corresponding advanced topics.
- Use permitted sample data only. Do not commit credentials, tokens, private data, or other secrets to the repository.

## Help and resources

- [Microsoft Fabric documentation](https://learn.microsoft.com/fabric/)
- [Microsoft Fabric community](https://community.fabric.microsoft.com/)
- [Repository issues](https://github.com/rritec/Microsoft-Fabric/issues)

Microsoft Fabric changes regularly. Check current Microsoft documentation for feature availability, licensing, limits, and interface steps.
