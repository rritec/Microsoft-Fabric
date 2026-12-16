# 📘 Fail a Pipeline for Data Quality Issues in Microsoft Fabric

## 🎯 Objective

This pipeline demonstrates how to detect a data quality issue in a Microsoft Fabric Lakehouse table and deliberately fail the pipeline when invalid data is found.

The pipeline:

- Uses a **Lookup** activity to count null values in a table.
- Uses an **If Condition** activity to test the count.
- Uses a **Fail** activity to stop the pipeline when null values are found.

---

## 🧱 Pipeline Name: `Fail_activity_for_data_quality_issues`

---

## 📝 Step-by-Step Navigation

### 🥇 Step 1: Create a New Pipeline

1. Go to **Microsoft Fabric** → **Data Engineering** workspace.
2. Navigate to **Data Pipelines**.
3. Click **New pipeline**.
4. Rename the pipeline to: `Fail_activity_for_data_quality_issues`.

---

### 🔍 Step 2: Add a Lookup Activity

1. From the **Activities** pane, drag a **Lookup** activity onto the canvas.
2. Rename it to `Lookup1`.
3. In the **Settings** tab, configure the connection:
   - **Data store type**: `Lakehouse`
   - **Lakehouse**: `lh_bronze`
   - **Root folder**: `Tables`
4. Set **Use query** to custom query and enter:

```sql
select count(*) as num_of_rows
from raw.tgt_emp
where comm is null
```

This query returns the number of rows where the `comm` column contains a null value.

Leave **First row only** enabled because the query returns one row containing the count.

---

### 🔀 Step 3: Add an If Condition Activity

1. Drag an **If Condition** activity onto the canvas.
2. Rename it to `If Condition1`.
3. Connect `If Condition1` after `Lookup1` using the **Succeeded** dependency condition.
4. In the **Expression** field, enter:

```text
@greater(activity('Lookup1').output.firstRow.num_of_rows,0)
```

This expression is `true` when at least one row has a null value in `comm`.

Leave **False activities** empty because no action is required when the data quality check passes.

---

### ❌ Step 4: Configure the Fail Activity

1. Inside the **If Condition1 True** section, add a **Fail** activity.
2. Rename it to `Fail1`.
3. Configure the activity:
   - **Message**: `comm column has null values`
   - **Error Code**: `Completeness`

The pipeline will fail only when `Lookup1` finds one or more rows with a null `comm` value.

---

## ▶️ Run and Verify

1. Publish the pipeline.
2. Run the pipeline.
3. If the `comm` column contains null values:
   - `Lookup1` succeeds.
   - `If Condition1` evaluates to `true`.
   - `Fail1` stops the pipeline with the custom message and error code.
4. If no null values exist:
   - `If Condition1` evaluates to `false`.
   - The pipeline completes successfully.

---

## 📋 Pipeline JSON

```json
{
    "name": "Fail_activity_for_data_quality_issues",
    "objectId": "419e3fd5-87d8-410d-a815-bac1cc6a32ea",
    "properties": {
        "activities": [
            {
                "name": "Lookup1",
                "type": "Lookup",
                "dependsOn": [],
                "policy": {
                    "timeout": "0.12:00:00",
                    "retry": 0,
                    "retryIntervalInSeconds": 30,
                    "secureOutput": false,
                    "secureInput": false
                },
                "typeProperties": {
                    "source": {
                        "type": "LakehouseTableSource",
                        "sqlReaderQuery": "select count(*) as num_of_rows from raw.tgt_emp where comm is null",
                        "partitionOption": "None"
                    },
                    "datasetSettings": {
                        "annotations": [],
                        "connectionSettings": {
                            "name": "lh_bronze",
                            "properties": {
                                "annotations": [],
                                "type": "Lakehouse",
                                "typeProperties": {
                                    "workspaceId": "132a171e-0a87-4519-9a3b-558429e3ea4b",
                                    "artifactId": "f533795b-bb9d-405c-9942-c191e1c13412",
                                    "rootFolder": "Tables"
                                },
                                "externalReferences": {
                                    "connection": "1b94c9e9-9997-4ffc-8434-74c05d2a3231"
                                }
                            }
                        },
                        "type": "LakehouseTable",
                        "schema": []
                    }
                }
            },
            {
                "name": "If Condition1",
                "type": "IfCondition",
                "dependsOn": [
                    {
                        "activity": "Lookup1",
                        "dependencyConditions": [
                            "Succeeded"
                        ]
                    }
                ],
                "typeProperties": {
                    "expression": {
                        "value": "@greater(activity('Lookup1').output.firstRow.num_of_rows,0)",
                        "type": "Expression"
                    },
                    "ifFalseActivities": [],
                    "ifTrueActivities": [
                        {
                            "name": "Fail1",
                            "type": "Fail",
                            "dependsOn": [],
                            "typeProperties": {
                                "message": "comm column has null values",
                                "errorCode": "Completeness"
                            }
                        }
                    ]
                }
            }
        ],
        "lastModifiedByObjectId": "8c233f9a-3c91-4fd0-8401-89e2cf1555b8",
        "lastPublishTime": "2026-12-15T13:23:09Z"
    }
}
```
