# Pipe_from_github_to_Lakehouse_deltaTable
---

## Copy a CSV file from GitHub into a Lakehouse Delta table

<img width="644" height="265" alt="image" src="https://github.com/user-attachments/assets/7fb652ef-71bd-4b18-808a-36a8bd7848c5" />


This chapter demonstrates a Copy data pipeline that reads `lab-data/emp.csv` from the `rritec/Microsoft-Fabric` GitHub repository and appends its rows to the `github_emp` table in a Lakehouse.

> The connection IDs and workspace/Lakehouse IDs in the example JSON are specific to one Fabric environment. Use the corresponding IDs and connection in your workspace.

---

## 1. Prepare the source CSV

The source file used in this example is:

- Repository: `rritec/Microsoft-Fabric`
- Branch: `main`
- File: `lab-data/emp.csv`
- GitHub relative URL: `rritec/Microsoft-Fabric/refs/heads/main/lab-data/emp.csv`

Ensure the CSV has a header row and is accessible to the HTTP connection you will use. For a private repository, configure access in the connection rather than embedding credentials in the pipeline JSON.

---

## 2. Create the pipeline

1. Open [Microsoft Fabric](https://app.fabric.microsoft.com) and go to your target workspace.
2. Select **New** → **Data pipeline**.
3. Name the pipeline `Pipe_from_github_to_Lakehouse_deltaTable`.
4. Add a **Copy data** activity.

---

## 3. Configure the source

1. Select the Copy activity and open **Source**.
2. Choose **DelimitedText** as the source format and select or create an HTTP connection.
3. Configure the connection for the raw GitHub content host, `https://raw.githubusercontent.com/`.
4. Set the relative URL to:

   ```text
   rritec/Microsoft-Fabric/refs/heads/main/lab-data/emp.csv
   ```

<img width="884" height="330" alt="image" src="https://github.com/user-attachments/assets/1965d1cb-af2f-45d1-a065-50ef05a98ee8" />

---

## 4. Configure the Lakehouse sink

1. Open **Sink** and choose **Lakehouse**.
2. Select the Lakehouse connection and the `Tables` root folder.
3. Set the destination table to `github_emp`.
4. Set write behavior to **Append**.
5. 
<img width="1031" height="333" alt="image" src="https://github.com/user-attachments/assets/72a6d033-5728-4625-b0b9-c2e2d1c4d68a" />


---

## 5. Configure mapping, publish, and run


4. Save 
5. Run it, 
6. Verify that rows from `emp.csv` were appended to the `github_emp` Lakehouse table.

---

## Pipeline JSON

<details>
<summary>Show pipeline JSON</summary>

```json
{
    "name": "Pipe_from_github_to_Lakehouse_deltaTable",
    "objectId": "842a7fbf-28f0-4e09-a79b-5caac52490a3",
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
                        "type": "DelimitedTextSource",
                        "storeSettings": {
                            "type": "HttpReadSettings",
                            "requestMethod": "GET"
                        },
                        "formatSettings": {
                            "type": "DelimitedTextReadSettings"
                        },
                        "datasetSettings": {
                            "annotations": [],
                            "type": "DelimitedText",
                            "typeProperties": {
                                "location": {
                                    "type": "HttpServerLocation",
                                    "relativeUrl": "rritec/Microsoft-Fabric/refs/heads/main/lab-data/emp.csv"
                                },
                                "columnDelimiter": ",",
                                "escapeChar": "\\",
                                "firstRowAsHeader": true,
                                "quoteChar": "\""
                            },
                            "schema": [],
                            "externalReferences": {
                                "connection": "3044eb7c-4886-45af-bf2b-071abc821266"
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
                                        "workspaceId": "e83ae7dc-086a-4cc2-8eb9-149d86e95baf",
                                        "artifactId": "4bbd18c2-8e63-497b-9fd3-e351c90a652f",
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
                                "schema": "",
                                "table": "github_emp"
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
                        }
                    }
                }
            }
        ],
        "lastModifiedByObjectId": "8c233f9a-3c91-4fd0-8401-89e2cf1555b8",
        "lastPublishTime": "2026-11-17T01:53:05Z"
    }
}
```

</details>
