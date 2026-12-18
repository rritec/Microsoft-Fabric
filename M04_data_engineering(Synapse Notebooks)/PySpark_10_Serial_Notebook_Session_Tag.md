# PySpark 10: Reuse a Spark session across serial notebooks

This example runs two Microsoft Fabric notebooks in sequence and uses a shared **Session tag** to request Spark session reuse. It is based on the latest pipeline definition at the end of this guide.

The pipeline optionally downloads AdventureWorksDW CSV files from the repository, then conditionally runs Bronze-to-Silver and Silver-to-Gold notebooks. Notebook activities are connected by success dependencies, so the Silver-to-Gold notebook starts only after Bronze-to-Silver succeeds. The matching session tag is `AdventureWorksDW`.

> A session tag is a reuse key, not a way to pass Python variables or DataFrames between notebooks. Persist intermediate results to the Lakehouse, as this example does with the Silver table. Fabric may start a new Spark session when reuse is unavailable, so correctness must not depend on session reuse.

## Notebook files and dependencies

The two notebooks are kept in the `labdata` folder under this section:

- Bronze to Silver: `M04_data_engineering(Synapse Notebooks)/labdata/01_bronze_to_silver.ipynb`
- Silver to Gold: `M04_data_engineering(Synapse Notebooks)/labdata/02_silver_to_gold.ipynb`

In Fabric, make sure each pipeline activity points to the intended notebook artifact in the workspace; a notebook's repository path alone does not configure its pipeline activity. Attach the notebooks to the Lakehouse used for the Bronze, Silver, and Gold data.

The pipeline's optional GitHub copy reads CSVs from the repository's root `Labdata/` folder and writes them to the Lakehouse at `Files/AdventureWorksDW/`. The source files are `FactInternetSale.csv`, `DimCustomer.csv`, `DimDate.csv`, and `DimSalesTerritory.csv`. If the notebook reads these files, use those Lakehouse paths (or update the pipeline sink and notebook paths together).

## Pipeline behavior

1. `ForEach1` iterates through the `src_files` array. It can copy up to five files concurrently when `pull_from_github` is true. When false, it skips the copy activities.
2. `If Condition1_copy1` runs `nb_bronze_to_silver` when `bronze_to_silver` is true. It passes `pipelineRunId` from the pipeline run ID and `loadDate` from the trigger time.
3. `If Condition1_copy1_copy1` runs `nb_silver_to_gold` when `silver_to_gold` is true. It depends on the previous condition activity succeeding.
4. Both notebook activities use the same workspace, connection, and `sessionTag` (`AdventureWorksDW`). The dependency between stages ensures serial execution.

The pipeline currently passes parameters only to the Bronze-to-Silver activity. If the Silver-to-Gold notebook needs `pipelineRunId` or `loadDate`, add the same Base parameters to that activity and declare them as parameter-cell variables in that notebook.

## Notebook and pipeline setup

- In the Bronze-to-Silver notebook, read the files from `Files/AdventureWorksDW/` if using the pipeline copy step, then write the transformed data to a persistent Silver Delta table.
- In the Silver-to-Gold notebook, read the persisted Silver table and write the Gold result. Do not rely on in-memory variables from the first notebook.
- Set the same Session tag, `AdventureWorksDW`, on both notebook activities.
- Set the three boolean switches to choose whether to copy files and run each transformation stage.
- Confirm `loadDate` has the format expected by the notebook. `@pipeline().TriggerTime` is a trigger timestamp; if the notebook expects a date such as `YYYY-MM-DD`, format it in the pipeline expression (for example, `@formatDateTime(pipeline().TriggerTime, 'yyyy-MM-dd')`).

## Verify the run

Run the pipeline and monitor the copy and notebook activities. When the relevant switches are true, verify that the source files landed in `Files/AdventureWorksDW/` and that the Silver and Gold tables were written successfully. Run the notebooks independently as well; the output should remain correct even if Fabric does not reuse the Spark session.

## Pipeline JSON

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
