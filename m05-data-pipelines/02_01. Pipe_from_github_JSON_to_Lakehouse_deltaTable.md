# Pipe_from_github_JSON_to_Lakehouse_deltaTable
---

## Copy a JSON file from GitHub into a Lakehouse Delta table

This chapter demonstrates a Copy data pipeline that reads `lab-data/emp.json` from the `rritec/Microsoft-Fabric` GitHub repository and appends its rows to the `raw.tgt_github_emp_json` table in a Lakehouse.

<img width="653" height="673" alt="image" src="https://github.com/user-attachments/assets/86d78d3d-202c-493c-b152-2feb05560209" />




---

## 1. use the source JSON

<img width="695" height="650" alt="image" src="https://github.com/user-attachments/assets/bb967184-b0ef-4d2a-aac1-21eaae387e5f" />


- Repository: `rritec/Microsoft-Fabric`
- Branch: `main`
- File: `lab-data/emp.json`
- GitHub relative URL: `rritec/Microsoft-Fabric/refs/heads/main/lab-data/emp.json`

The file contains an array of employee objects. Ensure the REST connection can access the raw GitHub content host. For a private repository, configure access in the connection rather than embedding credentials in the pipeline.

---

## 2. Create the pipeline

1. Open [Microsoft Fabric](https://app.fabric.microsoft.com) and go to your target workspace.
2. Select **New** → **Data pipeline**.
3. Name the pipeline `Pipeline_2_Pipe_from_SqlDatabase_to_Lakehouse_deltaTable` to match the supplied pipeline JSON. You can rename it to `Pipe_from_github_JSON_to_Lakehouse_deltaTable` if desired.
4. Add a **Copy data** activity.

---

## 3. Configure the source

<img width="845" height="449" alt="image" src="https://github.com/user-attachments/assets/5584069a-ec27-4160-8987-2b645a9ed8a9" />


---

## 4. Configure the Lakehouse sink

<img width="969" height="518" alt="image" src="https://github.com/user-attachments/assets/255d9393-a8a0-4fd8-a3bf-c1b15969e556" />


---

## 5. Configure mapping, publish, and run


3. Save 
4. Run it.
5. Verify that records from `emp.json` were appended to the `raw.tgt_github_emp_json` Lakehouse table.

---

## Pipeline JSON

<details>
<summary>Show pipeline JSON</summary>

```json
{
    "name": "Pipeline_2_Pipe_from_SqlDatabase_to_Lakehouse_deltaTable",
    "objectId": "868394ef-bd50-4b89-897f-02a151bfa48e",
    "properties": {
        "activities": [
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
                        "type": "RestSource",
                        "httpRequestTimeout": "00:01:40",
                        "requestInterval": "00.00:00:00.010",
                        "requestMethod": "GET",
                        "paginationRules": {
                            "supportRFC5988": "true"
                        },
                        "datasetSettings": {
                            "annotations": [],
                            "type": "RestResource",
                            "typeProperties": {
                                "relativeUrl": "rritec/Microsoft-Fabric/refs/heads/main/lab-data/emp.json"
                            },
                            "schema": [],
                            "externalReferences": {
                                "connection": "0c31d89e-f5ba-4b09-8487-4526b7be1595"
                            }
                        }
                    },
                    "sink": {
                        "type": "LakehouseTableSink",
                        "tableActionOption": "Append",
                        "partitionOption": "None",
                        "applyVOrder": false,
                        "enableTimestampNtz": false,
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
                            "schema": [],
                            "typeProperties": {
                                "schema": "raw",
                                "table": "tgt_github_emp_json"
                            }
                        }
                    },
                    "enableStaging": false,
                    "translator": {
                        "type": "TabularTranslator",
                        "typeConversion": true,
                        "typeConversionSettings": {
                            "allowDataTruncation": true,
                            "treatBooleanAsNumber": false
                        },
                        "columnFlattenSettings": {
                            "treatArrayAsString": false,
                            "treatStructAsString": false,
                            "flattenColumnDelimiter": "."
                        }
                    }
                }
            }
        ],
        "lastModifiedByObjectId": "8c233f9a-3c91-4fd0-8401-89e2cf1555b8",
        "lastPublishTime": "2026-11-18T13:10:44Z"
    }
}
```

</details>
