# Microsoft Fabric Course

![Course Badge](https://img.shields.io/badge/course-Microsoft%20Fabric-blue)

A practical collection of Microsoft Fabric tutorials, notebooks, data files, and examples. The course material is arranged in the repository's **existing module folders**. The outline below uses the actual folder and file names in this repository; 

Hands-on Microsoft Fabric labs, notebooks, and walkthroughs from RR ITEC's Forward Deployed Engineer (FDE) training, taught by RamReddy Myla. New lesson daily on YouTube, 200+ videos and growing.

**Start free:**
- 🎬 First 15 lessons free: https://datahexa.com/course/microsoft-fabric/
- 🛠️ Free Hands-On Workshop — every Saturday 9:00–10:00 AM EST / 7:30–8:30 PM IST, from Jan 2, 2027. Register free: https://forms.gle/TK6xKtEGJqa4q6bz8
- 📺 Daily Fabric lessons: [YouTube @RRITEC](https://www.youtube.com/@RRITEC)

**Choose how you learn:** Self-paced $250 (180 days) · Self-guided $500 · Instructor-led $600 (60 days, join anytime, no prerequisites)
Details: https://datahexa.com/course/microsoft-fabric/

⭐ Star this repo to follow new labs. Questions? Open an issue or join the Saturday workshop.

## How the course is organized

Each `M...` folder is an existing course module or topic area. Open a folder to find its Markdown walkthroughs, notebooks, and supporting files. Folder and chapter names below are reproduced from the repository.

### Course modules and existing topics

#### [m01-fabric-foundations](<m01-fabric-foundations/>)

Introduction to Fabric concepts, plus a knowledge check and demo:

- [Module 01_00_Introduction to Microsoft Fabric.md](<m01-fabric-foundations/Module 01_00_Introduction to Microsoft Fabric.md>)
- [Demo.md](<m01-fabric-foundations/Demo.md>)
- [Module 01_01_Microsoft_Fabric_Intro_MCQs.md](<m01-fabric-foundations/Module 01_01_Microsoft_Fabric_Intro_MCQs.md>)

#### [m02-lakehouse-and-delta-lake](<m02-lakehouse-and-delta-lake/>)

Lakehouse, Delta tables, table formats, and schema evolution:

- [00_Open Table Formats.md](<m02-lakehouse-and-delta-lake/00_Open Table Formats.md>)
- [01_Lakehouse.md](<m02-lakehouse-and-delta-lake/01_Lakehouse.md>)
- [02_Delta_table_ACID_operations.md](<m02-lakehouse-and-delta-lake/02_Delta_table_ACID_operations.md>)
- [03_Time Travel.md](<m02-lakehouse-and-delta-lake/03_Time Travel.md>)
- [04_Delta_table_Schema_Evolution.md](<m02-lakehouse-and-delta-lake/04_Delta_table_Schema_Evolution.md>)
- [04nb_Schema evolution for Delta tables.ipynb](<m02-lakehouse-and-delta-lake/04nb_Schema evolution for Delta tables.ipynb>)
- `Archive/` contains archived notebooks.

#### [m03-sql-analytics-endpoint](<m03-sql-analytics-endpoint/>)

Query and consume Lakehouse data using the SQL analytics endpoint:

- [Module 03_00_SQL analytics endpoint - SQL Query.md](<m03-sql-analytics-endpoint/Module 03_00_SQL analytics endpoint - SQL Query.md>)
- [Module 03_01_SQL Analytics Endpoint - Visual Query Examples.md](<m03-sql-analytics-endpoint/Module 03_01_SQL Analytics Endpoint - Visual Query Examples.md>)
- [Module 03_02_SQL Analytics Endpoint - Notebook.ipynb](<m03-sql-analytics-endpoint/Module 03_02_SQL Analytics Endpoint - Notebook.ipynb>)
- [Module 03_04_SQL Analytics Endpoint - Report.md](<m03-sql-analytics-endpoint/Module 03_04_SQL Analytics Endpoint - Report.md>)
- `archive/` contains an archived notebook.

#### [m04-python-and-pyspark](<m04-python-and-pyspark/>)

Python and PySpark examples, including custom modules and field encryption:

- [First_module.py](<m04-python-and-pyspark/First_module.py>)
- [Import Custom Modules in Fabric.ipynb](<m04-python-and-pyspark/Import Custom Modules in Fabric.ipynb>)
- [PySpark_Field_Encryption_decryption.ipynb](<m04-python-and-pyspark/PySpark_Field_Encryption_decryption.ipynb>)
- [readme.md](<m04-python-and-pyspark/readme.md>)

#### [m05-data-pipelines](<m05-data-pipelines/>)

Pipeline ingestion, orchestration, scheduling, control flow, and transformations:

- [01. Lakehouse_file_to_Lakehouse_Delta_Table_pipe.md](<m05-data-pipelines/01. Lakehouse_file_to_Lakehouse_Delta_Table_pipe.md>)
    - additional columns
    - Lakehouse artifact connection
    - wildcard file path
    - list of files
    - Overwrite
    - Upsert
- [02. Pipe_from_SqlDatabase_to_Lakehouse_deltaTable.md](<m05-data-pipelines/02. Pipe_from_SqlDatabase_to_Lakehouse_deltaTable.md>)
- [03. Pipe_Load_multiple_sheets_of_excel.md](<m05-data-pipelines/03. Pipe_Load_multiple_sheets_of_excel.md>)
- [04. Pipe Load Excel Sheets Dynamically to Lakehouse.md](<m05-data-pipelines/04. Pipe Load Excel Sheets Dynamically to Lakehouse.md>)
- [05. Pipe Export_EMP_to_Lakehouse_Pipeline.md](<m05-data-pipelines/05. Pipe Export_EMP_to_Lakehouse_Pipeline.md>)
- [06. pipe_Load_file_if_available.md](<m05-data-pipelines/06. pipe_Load_file_if_available.md>)
- [07. Pipe_Branch Files using Switch.md](<m05-data-pipelines/07. Pipe_Branch Files using Switch.md>)
- [08. Pipe to Incrementally load data.md](<m05-data-pipelines/08. Pipe to Incrementally load data.md>)
- [09. Pipe_Scheduling and Triggers.md](<m05-data-pipelines/09. Pipe_Scheduling and Triggers.md>)
- [10. Pipe_Execute_Pipeline_Activity.md](<m05-data-pipelines/10. Pipe_Execute_Pipeline_Activity.md>)
- [11. Pipe Load Data from API to lakehouse table.md](<m05-data-pipelines/11. Pipe Load Data from API to lakehouse table.md>)
- [12. Pipe Mail or Teams Notifications.md](<m05-data-pipelines/12. Pipe Mail or Teams Notifications.md>)
- [13. Pipe_Delete_outlook_Teams_Activity.md](<m05-data-pipelines/13. Pipe_Delete_outlook_Teams_Activity.md>)
- [14. Pipe_Fail_Activity.md](<m05-data-pipelines/14. Pipe_Fail_Activity.md>)
- [15. Pipe_Monitor File Arrival Using Until Loop.md](<m05-data-pipelines/15. Pipe_Monitor File Arrival Using Until Loop.md>)
- [ADF17_Create Dataflow equal to sql query.md](<m05-data-pipelines/ADF17_Create Dataflow equal to sql query.md>)
- [ADF18_Replicate DataFlows logic in copy activity.md](<m05-data-pipelines/ADF18_Replicate DataFlows logic in copy activity.md>)
- [ADF19_Split Transformation.md](<m05-data-pipelines/ADF19_Split Transformation.md>)
- [ADF21_UNION_transformation.md](<m05-data-pipelines/ADF21_UNION_transformation.md>)
- [ADF22_Derived_Column_Transformation.md](<m05-data-pipelines/ADF22_Derived_Column_Transformation.md>)
- [ADF24_1_Transformations in Stored Procedure.md](<m05-data-pipelines/ADF24_1_Transformations in Stored Procedure.md>)
- [ADF24_2_Transformations in Stored Procedure.md](<m05-data-pipelines/ADF24_2_Transformations in Stored Procedure.md>)
- [ADF25_00_Transformation_in_pyspark_notebook.ipynb](<m05-data-pipelines/ADF25_00_Transformation_in_pyspark_notebook.ipynb>)
- [ADF25_01_Transformation_in_pyspark_notebook.md](<m05-data-pipelines/ADF25_01_Transformation_in_pyspark_notebook.md>)
- Supporting files: [master_ingestion_pipeline.json](<m05-data-pipelines/master_ingestion_pipeline.json>), [nb_Metadata_Configuration.ipynb](<m05-data-pipelines/nb_Metadata_Configuration.ipynb>), and `archive/`.

#### [m06-notebooks-data-engineering](<m06-notebooks-data-engineering/>)

Notebook and PySpark data engineering examples. The folder name is retained exactly as it exists in the repository:

- [PySpark_00_NotebookUtils.ipynb](<m06-notebooks-data-engineering/PySpark_00_NotebookUtils.ipynb>)
- [PySpark_01.Read Csv File.ipynb](<m06-notebooks-data-engineering/PySpark_01.Read Csv File.ipynb>)
- [PySpark_02.Read JSON File.ipynb](<m06-notebooks-data-engineering/PySpark_02.Read JSON File.ipynb>)
- [PySpark_03.Read XML File.ipynb](<m06-notebooks-data-engineering/PySpark_03.Read XML File.ipynb>)
- [PySpark_04.Read  parquet File.ipynb](<m06-notebooks-data-engineering/PySpark_04.Read  parquet File.ipynb>)
- [PySpark_05.Read Bronze layer apply transformation and write into silver layer.ipynb](<m06-notebooks-data-engineering/PySpark_05.Read Bronze layer apply transformation and write into silver layer.ipynb>)
- [PySpark_06.Read Bronze layer apply transformation and write into silver layer2.ipynb](<m06-notebooks-data-engineering/PySpark_06.Read Bronze layer apply transformation and write into silver layer2.ipynb>)
- [PySpark_07_more_used_functions.ipynb](<m06-notebooks-data-engineering/PySpark_07_more_used_functions.ipynb>)
- [PySpark_08_partition_pruning.md](<m06-notebooks-data-engineering/PySpark_08_partition_pruning.md>)
- [PySpark_09_Identity_columns.ipynb](<m06-notebooks-data-engineering/PySpark_09_Identity_columns.ipynb>)
- [PySpark_10_Serial_Notebook_Session_Tag.md](<m06-notebooks-data-engineering/PySpark_10_Serial_Notebook_Session_Tag.md>)
- [PySpark_11_Materialized_Lake_Views.md](<m06-notebooks-data-engineering/PySpark_11_Materialized_Lake_Views.md>)
- [PySpark_12_VACUUM_OPTIMIZE_Liquid_Clustering.md](<m06-notebooks-data-engineering/PySpark_12_VACUUM_OPTIMIZE_Liquid_Clustering.md>)
- `archive/` contains an archived version of a PySpark functions lesson.

#### [m07-power-bi](<m07-power-bi/>)

- [readme.md](<m07-power-bi/readme.md>)

#### [m08-data-warehouse-and-tsql](<m08-data-warehouse-and-tsql/>)

Warehouse creation, ingestion, T-SQL, transformations, query building, and access control:

- [00_Create_Datawarehouse.md](<m08-data-warehouse-and-tsql/00_Create_Datawarehouse.md>)
- [01_Ingest data into a Warehouse using Data Pipeline.md](<m08-data-warehouse-and-tsql/01_Ingest data into a Warehouse using Data Pipeline.md>)
- [02_Create tables with T-SQL in a warehouse.md](<m08-data-warehouse-and-tsql/02_Create tables with T-SQL in a warehouse.md>)
- [03_Clone a table with T-SQL in a Warehouse.md](<m08-data-warehouse-and-tsql/03_Clone a table with T-SQL in a Warehouse.md>)
- [04_Transform data with a stored procedure in a Warehouse.md](<m08-data-warehouse-and-tsql/04_Transform data with a stored procedure in a Warehouse.md>)
- [05_Create a query with the visual query builder in a Warehouse.md](<m08-data-warehouse-and-tsql/05_Create a query with the visual query builder in a Warehouse.md>)
- [06. Warehouse Schema-Level Access Control .md](<m08-data-warehouse-and-tsql/06. Warehouse Schema-Level Access Control .md>)
- [07. Identity_Column.md](<m08-data-warehouse-and-tsql/07. Identity_Column.md>)

#### [m09-environments-and-libraries](<m09-environments-and-libraries/>)

Environment setup, libraries, and pipeline validation resources:

- [Fabric_Environment_Resources_Guide.ipynb](<m09-environments-and-libraries/Fabric_Environment_Resources_Guide.ipynb>)
- [Fabric_Mimesis_External_Library_Guide.ipynb](<m09-environments-and-libraries/Fabric_Mimesis_External_Library_Guide.ipynb>)
- [Fabric_Pipeline_Validator_v3.ipynb](<m09-environments-and-libraries/Fabric_Pipeline_Validator_v3.ipynb>)
- [Microsoft_Fabric_Custom_Library_Guide.ipynb](<m09-environments-and-libraries/Microsoft_Fabric_Custom_Library_Guide.ipynb>)
- Supporting files: [config.yml](<m09-environments-and-libraries/config.yml>), [helpers.py](<m09-environments-and-libraries/helpers.py>), [lookup.csv](<m09-environments-and-libraries/lookup.csv>), [pipeline_validator.py](<m09-environments-and-libraries/pipeline_validator.py>), [readme.md](<m09-environments-and-libraries/readme.md>), [sales_summary.sql](<m09-environments-and-libraries/sales_summary.sql>), and [schema.json](<m09-environments-and-libraries/schema.json>).

#### [m10-eventhouse-and-kql](<m10-eventhouse-and-kql/>)

- [readme.md](<m10-eventhouse-and-kql/readme.md>)

#### [m11-real-time-intelligence](<m11-real-time-intelligence/>)

Eventhouse, Real-Time hub, KQL database transformations, dashboards, reports, and alerts:

- [01_Set up Eventhouse.md](<m11-real-time-intelligence/01_Set up Eventhouse.md>)
- [02_Get data in the Real-Time hub.md](<m11-real-time-intelligence/02_Get data in the Real-Time hub.md>)
- [03_Transform data in a KQL database Bronze and Silver.md](<m11-real-time-intelligence/03_Transform data in a KQL database Bronze and Silver.md>)
- [04_Create a materialized view(Gold Layer).md](<m11-real-time-intelligence/04_Create a materialized view(Gold Layer).md>)
- [05_Create a Real-Time Dashboard.md](<m11-real-time-intelligence/05_Create a Real-Time Dashboard.md>)
- [06_Create a Power BI report.md](<m11-real-time-intelligence/06_Create a Power BI report.md>)
- [07_Set an alert on your event stream.md](<m11-real-time-intelligence/07_Set an alert on your event stream.md>)

#### [archive/m12-data-science](<archive/m12-data-science/>)

- [Data Overload to Instant Insights.ipynb](<archive/m12-data-science/Data Overload to Instant Insights.ipynb>)
- [test.md](<archive/m12-data-science/test.md>)

#### [archive/m13-ai-and-data-agents](<archive/m13-ai-and-data-agents/>)

- [AI Tools in Microsoft Fabric - Data Wrangler.md](<archive/m13-ai-and-data-agents/AI Tools in Microsoft Fabric - Data Wrangler.md>)

#### [m14-devops-and-cicd](<m14-devops-and-cicd/>)

Deployment planning and deployment pipeline material:

- [01-deployment-pipelines.md](<m14-devops-and-cicd/01-deployment-pipelines.md>)
- [02-item-reference-variable-type.md](<m14-devops-and-cicd/02-item-reference-variable-type.md>)
- [deployment-plan.md](<m14-devops-and-cicd/deployment-plan.md>)
- Supporting images are stored in this folder and in `media/`.

#### [m16-interview-preparation](<m16-interview-preparation/>)

Interview practice and technical examples:

- [Getting the Latest Transaction.ipynb](<m16-interview-preparation/Getting the Latest Transaction.ipynb>)
- [Mapping_among_pipelinename_activity_sparkpool.md](<m16-interview-preparation/Mapping_among_pipelinename_activity_sparkpool.md>)
- [Parent_child_pipelines_mapping_in_ADF.md](<m16-interview-preparation/Parent_child_pipelines_mapping_in_ADF.md>)
- [PySpark.md](<m16-interview-preparation/PySpark.md>)
- [Reading_json_and getting _latest_seat_num_per_booking.ipynb](<m16-interview-preparation/Reading_json_and getting _latest_seat_num_per_booking.ipynb>)
- [ai_test.md](<m16-interview-preparation/ai_test.md>)

#### [m15-architecture-patterns](<m15-architecture-patterns/>)

- [Kappa_Architecture_Demo_NYC_Taxi.ipynb](<m15-architecture-patterns/Kappa_Architecture_Demo_NYC_Taxi.ipynb>)
- [readme.md](<m15-architecture-patterns/readme.md>)

#### [m17-practice-projects](<m17-practice-projects/>)

Miscellaneous exercises, questions, and course planning:

- [IQ/01.Questions.md](<m17-practice-projects/IQ/01.Questions.md>)
- [Misc/01. Load Files into One Lake Table.md](<m17-practice-projects/Misc/01. Load Files into One Lake Table.md>)
- [Misc/02. Combine two Bronze tables and load into silver lake.md](<m17-practice-projects/Misc/02. Combine two Bronze tables and load into silver lake.md>)
- [Misc/Data Analytics Solutions.md](<m17-practice-projects/Misc/Data Analytics Solutions.md>)
- [poster.md](<m17-practice-projects/poster.md>)
- [tasklist.md](<m17-practice-projects/tasklist.md>)

### Other repository resources

These are also existing repository paths, but they are supporting material rather than sequential course modules:

- **[`lab-data/`](<lab-data/>)** — sample CSV, JSON, XML, TXT, Excel, and Parquet files used by exercises, with `dev/`, `test/`, `prod/`, and `media/` subfolders.
- **[`setup-notebooks/`](<notebooks/>)** — [01.init_setup.ipynb](<notebooks/01.init_setup.ipynb>), [02. Actual_code.ipynb](<notebooks/02. Actual_code.ipynb>), [03. add_source_data.ipynb](<notebooks/03. add_source_data.ipynb>), and [test.md](<notebooks/test.md>).
- **[`recap.md`](recap.md)** and **[`weeklyplan.md`](weeklyplan.md)** — recap and weekly planning material.
- **[`ai-skills/`](<skills/>)** — a separate Microsoft Fabric AI skills collection, including its own documentation and plugin files. It is not a numbered course module.
- **[`CONTRIBUTING.md`](CONTRIBUTING.md)** and **[`LICENSE`](LICENSE)** — repository contribution guidance and license.

> **Navigation note:** The repository currently has a mix of module numbering and topic folders (for example, `M02_...` and `M06_...` each contain multiple folders). This README follows those names exactly so every link corresponds to an existing path. It does not rename, move, or claim to create course files.

## Suggested learning progression using the current files

The existing material can be followed approximately in this sequence:

1. Start with [m01-fabric-foundations](<m01-fabric-foundations/>).
2. Learn Lakehouse and Delta concepts in [m02-lakehouse-and-delta-lake](<m02-lakehouse-and-delta-lake/>), then explore the SQL analytics endpoint and Python/PySpark folders under the `M02_...` topic areas.
3. Practice ingestion and orchestration with [m05-data-pipelines](<m05-data-pipelines/>).
4. Continue with [m06-notebooks-data-engineering](<m06-notebooks-data-engineering/>) for notebook-based data engineering.
5. Explore [m08-data-warehouse-and-tsql](<m08-data-warehouse-and-tsql/>) for Warehouse and T-SQL examples, alongside [m07-power-bi](<m07-power-bi/>).
6. Study event-based analytics in [m10-eventhouse-and-kql](<m10-eventhouse-and-kql/>) and [m11-real-time-intelligence](<m11-real-time-intelligence/>).
7. Archived modules: [archive/m12-data-science](<archive/m12-data-science/>) and [archive/m13-ai-and-data-agents](<archive/m13-ai-and-data-agents/>).
8. Review deployment examples in [m14-devops-and-cicd](<m14-devops-and-cicd/>), architecture examples in [m15-architecture-patterns](<m15-architecture-patterns/>), and practice material in [m16-interview-preparation](<m16-interview-preparation/>) and [m17-practice-projects](<m17-practice-projects/>).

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
