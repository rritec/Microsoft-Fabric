# PySpark 10: Reuse a Spark session across serial notebooks

This example runs two Microsoft Fabric notebooks in sequence and uses the same **Session tag** to request Spark session reuse.

The pipeline can copy AdventureWorksDW CSV files from GitHub, run the Bronze-to-Silver notebook, and then run the Silver-to-Gold notebook. The second notebook starts only after the first notebook succeeds. The shared session tag is `AdventureWorksDW`.

> **Session tag behavior:** The tag requests reuse of a Spark session. It does not share Python variables or DataFrames between notebook runs. Persist the Silver result to a Lakehouse table and use activity dependencies to enforce serial execution.

## Navigation

- [Step 1: Prepare and test the notebooks](#step-1-prepare-and-test-the-notebooks)
- [Step 2: Create and configure the pipeline](#step-2-create-and-configure-the-pipeline)
- [Verify the complete run](#verify-the-complete-run)
- [Pipeline JSON](#pipeline-json)

# Step 1: Prepare and test the notebooks

Use the following repository paths:

- Bronze to Silver: [`M04_data_engineering(Synapse Notebooks)/labdata/01_bronze_to_silver.ipynb`](labdata/01_bronze_to_silver.ipynb)
- Silver to Gold: [`M04_data_engineering(Synapse Notebooks)/labdata/02_silver_to_gold.ipynb`](labdata/02_silver_to_gold.ipynb)

## 1.1 Open each notebook

1. In the Fabric workspace, open the workspace for `M04_data_engineering(Synapse Notebooks)`.
2. Open `labdata/01_bronze_to_silver.ipynb`.
3. Open `labdata/02_silver_to_gold.ipynb`.
4. Attach both notebooks to the same Lakehouse and workspace environment.

The repository path identifies the source file. It does not automatically configure a pipeline activity. Select the imported Fabric notebook artifact when creating the pipeline activities.

## 1.2 Prepare the input files

The pipeline's copy step reads these files from the repository's `Labdata/` folder:

- `FactInternetSale.csv`
- `DimCustomer.csv`
- `DimDate.csv`
- `DimSalesTerritory.csv`

It writes them to the Lakehouse at:

```text
Files/AdventureWorksDW/
```

Keep the notebook source paths and pipeline destination folder consistent.

## 1.3 Configure the Bronze-to-Silver notebook

The first notebook should:

1. Read the four CSV files from `Files/AdventureWorksDW/`.
2. Clean and join the fact and dimension data.
3. Add `PipelineRunId` and `LoadDate` columns if run metadata is required.
4. Write the result as `silver_adventureworks_sales`.

The notebook can use these pipeline parameters:

```python
pipelineRunId = ""
loadDate = ""
```

Mark the cell containing these variables as the parameter cell.

## 1.4 Configure the Silver-to-Gold notebook

The second notebook should read persisted data:

```python
silver = spark.read.table("silver_adventureworks_sales")
```

It should aggregate the Silver table and write `gold_monthly_territory_sales`. Do not reference Python variables or DataFrames created by the Bronze-to-Silver notebook.

## 1.5 Test both notebooks independently

1. Run `01_bronze_to_silver.ipynb` first.
2. Confirm that `silver_adventureworks_sales` exists in the Lakehouse.
3. Run `02_silver_to_gold.ipynb`.
4. Confirm that `gold_monthly_territory_sales` exists.

This verifies that both notebooks work whether Fabric reuses the Spark session or creates a new one.

[Return to Navigation](#navigation) | [Continue to Step 2](#step-2-create-and-configure-the-pipeline)

# Step 2: Create and configure the pipeline

Create a Fabric Data Pipeline and add the following activities.

The pipeline canvas should show the serial notebook flow:

![Fabric pipeline canvas with the ForEach and condition activities](https://github.com/user-attachments/assets/c78695f2-48ae-48bf-a558-0e798743269c)

The final flow is:

```text
ForEach1
  -> If Condition1_copy1
    -> If Condition1_copy1_copy1
```

## 2.1 Add the file-copy loop

Add a `ForEach` activity named `ForEach1`.

- Set **Items** to `@pipeline().parameters.src_files`.
- Set **Sequential** to off.
- Set **Batch count** to `5`.
- Add an **If Condition** activity named `If Condition1` inside the loop.
- Set its expression to `@pipeline().parameters.pull_from_github`.
- Add the `Copy data1` activity to the true branch.
- Keep the false branch empty.

The copy activity should read from the Microsoft-Fabric `Labdata/` folder and write each file to `Files/AdventureWorksDW/` in the Lakehouse.

## 2.2 Add the Bronze-to-Silver notebook

Add an `If Condition` activity named `If Condition1_copy1` after `ForEach1`.

- Set **Expression** to `@pipeline().parameters.bronze_to_silver`.
- On the true branch, add notebook `nb_bronze_to_silver`.
- Select `01_bronze_to_silver.ipynb` in the workspace.
- Set **Session tag** to `AdventureWorksDW`.
- Configure the **Base parameters**:
  - `pipelineRunId` = `@pipeline().RunId`
  - `loadDate` = `@pipeline().TriggerTime`
- Add an **On success** dependency from `ForEach1` to this condition.

Configure the notebook activity as shown:

![Bronze-to-Silver notebook activity settings](https://github.com/user-attachments/assets/4a2f98a1-bb4f-46f3-b6e0-a990f5cf3ec9)

Use the exact Base parameter names and values:

| Name | Type | Value |
|---|---|---|
| `pipelineRunId` | String | `@pipeline().RunId` |
| `loadDate` | String | `@pipeline().TriggerTime` |

The parameter names must match the parameter-cell variables in `01_bronze_to_silver.ipynb`.

If the notebook parameter expects `YYYY-MM-DD`, format the trigger time in the pipeline:

```text
@formatDateTime(pipeline().TriggerTime, 'yyyy-MM-dd')
```

## 2.3 Add the Silver-to-Gold notebook

Add an `If Condition` activity named `If Condition1_copy1_copy1` after `If Condition1_copy1`.

- Set **Expression** to `@pipeline().parameters.silver_to_gold`.
- On the true branch, add notebook `nb_silver_to_gold`.
- Select `02_silver_to_gold.ipynb` in the workspace.
- Set **Session tag** to `AdventureWorksDW`.
- Add an **On success** dependency from `If Condition1_copy1` to this condition.

Both notebook activities must use the same workspace, Lakehouse/environment configuration, and session tag to make session reuse possible.

If `02_silver_to_gold.ipynb` also uses pipeline metadata, add matching Base parameters to `nb_silver_to_gold` and define corresponding parameter-cell variables in the notebook.

## 2.4 Configure pipeline parameters

| Parameter | Type | Default | Purpose |
|---|---|---|---|
| `src_files` | Array | Four AdventureWorksDW CSV names | Files copied in `ForEach1` |
| `pull_from_github` | Bool | `true` | Enables the GitHub copy branch |
| `bronze_to_silver` | Bool | `true` | Runs the Bronze-to-Silver notebook |
| `silver_to_gold` | Bool | `true` | Runs the Silver-to-Gold notebook |

The pipeline Parameters tab should appear as follows:

![Fabric pipeline parameters array and switch settings](https://github.com/user-attachments/assets/71f944f0-0aff-4468-88a2-ad4a980d2f2b)

[Return to Navigation](#navigation) | [Back to Step 1](#step-1-prepare-and-test-the-notebooks) | [Continue to Verification](#verify-the-complete-run)

# Verify the complete run

1. Run the pipeline.
2. If `pull_from_github` is true, confirm the four files exist under `Files/AdventureWorksDW/`.
3. If `bronze_to_silver` is true, confirm `silver_adventureworks_sales` exists and contains the expected rows.
4. If `silver_to_gold` is true, confirm `gold_monthly_territory_sales` exists and contains the expected totals.
5. Confirm both notebook activities have the exact session tag `AdventureWorksDW`.

A successful run is the validation target even if Fabric starts separate Spark sessions for the two notebooks.

The Monitor view should show the pipeline status as **Succeeded** and all three copy/notebook stages as successful:

![Successful pipeline run showing the ForEach, copy, Bronze-to-Silver, and Silver-to-Gold activities](https://github.com/user-attachments/assets/b5d94d04-d5b4-4c2b-84a3-6404478da32c)

[Return to Navigation](#navigation) | [Back to Step 2](#step-2-create-and-configure-the-pipeline)

# Pipeline JSON

The latest pipeline definition is included below:

```json
{
    "name": "Reuse a Spark session across serial notebooks",
    "objectId": "507f975d-3f40-4b5c-9051-8a4d12c1da44",
    "properties": {
        "activities": [
            {
                "name": "ForEach1",
                "type": "ForEach",
                "dependsOn": [],
                "typeProperties": {
                    "items": {
                        "value": "@pipeline().parameters.src_files",
                        "type": "Expression"
                    },
                    "isSequential": false,
                    "batchCount": 5,
                    "activities": [
                        {
                            "name": "If Condition1",
                            "type": "IfCondition",
                            "dependsOn": [],
                            "typeProperties": {
                                "expression": {
                                    "value": "@pipeline().parameters.pull_from_github",
                                    "type": "Expression"
                                },
                                "ifFalseActivities": [],
                                "ifTrueActivities": [
                                    {
                                        "name": "Copy data1",
                                        "type": "Copy",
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
                                                "type": "BinarySource",
                                                "storeSettings": {
                                                    "type": "HttpReadSettings",
                                                    "requestMethod": "GET"
                                                },
                                                "formatSettings": {
                                                    "type": "BinaryReadSettings"
                                                },
                                                "datasetSettings": {
                                                    "annotations": [],
                                                    "type": "Binary",
                                                    "typeProperties": {
                                                        "location": {
                                                            "type": "HttpServerLocation",
                                                            "relativeUrl": {
                                                                "value": "@concat('/rritec/Microsoft-Fabric/refs/heads/main/Labdata/',item())",
                                                                "type": "Expression"
                                                            }
                                                        }
                                                    },
                                                    "externalReferences": {
                                                        "connection": "31edcec0-86e7-4fe8-9625-e532eb2c7d0a"
                                                    }
                                                }
                                            },
                                            "sink": {
                                                "type": "BinarySink",
                                                "storeSettings": {
                                                    "type": "LakehouseWriteSettings"
                                                },
                                                "datasetSettings": {
                                                    "annotations": [],
                                                    "connectionSettings": {
                                                        "name": "lh_bronze",
                                                        "properties": {
                                                            "annotations": [],
                                                            "type": "Lakehouse",
                                                            "typeProperties": {
                                                                "workspaceId": "e83ae7dc-086a-4cc2-8eb9-149d86e95baf",
                                                                "artifactId": "4bbd18c2-8e63-497b-9fd3-e351c90a652f",
                                                                "rootFolder": "Files"
                                                            },
                                                            "externalReferences": {
                                                                "connection": "1b94c9e9-9997-4ffc-8434-74c05d2a3231"
                                                            }
                                                        }
                                                    },
                                                    "type": "Binary",
                                                    "typeProperties": {
                                                        "location": {
                                                            "type": "LakehouseLocation",
                                                            "fileName": {
                                                                "value": "@item()",
                                                                "type": "Expression"
                                                            },
                                                            "folderPath": "AdventureWorksDW"
                                                        }
                                                    }
                                                }
                                            },
                                            "enableStaging": false
                                        }
                                    }
                                ]
                            }
                        }
                    ]
                }
            },
            {
                "name": "If Condition1_copy1",
                "type": "IfCondition",
                "dependsOn": [
                    {
                        "activity": "ForEach1",
                        "dependencyConditions": [
                            "Succeeded"
                        ]
                    }
                ],
                "typeProperties": {
                    "expression": {
                        "value": "@pipeline().parameters.bronze_to_silver",
                        "type": "Expression"
                    },
                    "ifFalseActivities": [],
                    "ifTrueActivities": [
                        {
                            "name": "nb_bronze_to_silver",
                            "type": "TridentNotebook",
                            "dependsOn": [],
                            "policy": {
                                "timeout": "0.12:00:00",
                                "retry": 0,
                                "retryIntervalInSeconds": 30,
                                "secureOutput": false,
                                "secureInput": false
                            },
                            "typeProperties": {
                                "notebookId": "12d59eb3-45f2-4e24-ab57-99227d855c20",
                                "workspaceId": "e83ae7dc-086a-4cc2-8eb9-149d86e95baf",
                                "parameters": {
                                    "pipelineRunId": {
                                        "value": {
                                            "value": "@pipeline().RunId",
                                            "type": "Expression"
                                        },
                                        "type": "string"
                                    },
                                    "loadDate": {
                                        "value": {
                                            "value": "@pipeline().TriggerTime",
                                            "type": "Expression"
                                        },
                                        "type": "string"
                                    }
                                },
                                "sessionTag": "AdventureWorksDW"
                            },
                            "externalReferences": {
                                "connection": "251cd04a-92c3-44a2-abe5-40d0999c0c57"
                            }
                        }
                    ]
                }
            },
            {
                "name": "If Condition1_copy1_copy1",
                "type": "IfCondition",
                "dependsOn": [
                    {
                        "activity": "If Condition1_copy1",
                        "dependencyConditions": [
                            "Succeeded"
                        ]
                    }
                ],
                "typeProperties": {
                    "expression": {
                        "value": "@pipeline().parameters.silver_to_gold",
                        "type": "Expression"
                    },
                    "ifFalseActivities": [],
                    "ifTrueActivities": [
                        {
                            "name": "nb_silver_to_gold",
                            "type": "TridentNotebook",
                            "dependsOn": [],
                            "policy": {
                                "timeout": "0.12:00:00",
                                "retry": 0,
                                "retryIntervalInSeconds": 30,
                                "secureOutput": false,
                                "secureInput": false
                            },
                            "typeProperties": {
                                "notebookId": "1d8d915d-83ad-42f8-a1b0-ac5d50bc6657",
                                "workspaceId": "e83ae7dc-086a-4cc2-8eb9-149d86e95baf",
                                "sessionTag": "AdventureWorksDW"
                            },
                            "externalReferences": {
                                "connection": "251cd04a-92c3-44a2-abe5-40d0999c0c57"
                            }
                        }
                    ]
                }
            }
        ],
        "parameters": {
            "src_files": {
                "type": "array",
                "defaultValue": [
                    "FactInternetSale.csv",
                    "DimCustomer.csv",
                    "DimDate.csv",
                    "DimSalesTerritory.csv"
                ]
            },
            "pull_from_github": {
                "type": "Bool",
                "defaultValue": true
            },
            "bronze_to_silver": {
                "type": "bool",
                "defaultValue": true
            },
            "silver_to_gold": {
                "type": "bool",
                "defaultValue": true
            }
        },
        "lastModifiedByObjectId": "8c233f9a-3c91-4fd0-8401-89e2cf1555b8",
        "lastPublishTime": "2026-12-18T18:32:29Z"
    }
}
```

[Return to Navigation](#navigation)
