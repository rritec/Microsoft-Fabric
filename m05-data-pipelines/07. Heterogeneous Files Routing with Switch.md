# Microsoft Fabric Data Pipeline: Heterogeneous File Routing with Switch

This exercise documents `Pipeline_Heterogeneous_Files_Routing`, a Microsoft Fabric pipeline that reads source-to-target mappings from a Lakehouse JSON configuration, checks whether each source file exists, and routes files by extension using a **Switch** activity.

<img width="770" height="448" alt="image" src="https://github.com/user-attachments/assets/f545cc47-f432-4acc-b441-81668a315c9f" />


## Objective

For each entry in the routing configuration, the pipeline:

1. Reads the file and target mapping.
2. Checks whether the file exists in the Lakehouse.
3. Identifies its extension.
4. Routes CSV, JSON, or XML files to a format-specific copy activity.
5. Skips missing files and leaves unsupported formats to the Switch default branch.

## Parameter File

The supplied configuration is `lab-data/parameterFileRouting.json` in the repository. Copy it into the Lakehouse `Files` area used by the pipeline, for example:

```text
Files/config/parameterFileRouting.json
```

The file contains these mappings:

```json
{
  "srcs_tgts": [
    {
      "folderName": "01_struct/ap",
      "fileName": "accounts_payable.csv",
      "schemaName": "ap",
      "tableName": "accounts_payable"
    },
    {
      "folderName": "01_struct/ar",
      "fileName": "accounts_receivable.csv",
      "schemaName": "ar",
      "tableName": "accounts_receivable"
    },
    {
      "folderName": "01_struct/gl",
      "fileName": "general_ledger.csv",
      "schemaName": "gl",
      "tableName": "general_ledger"
    },
    {
      "folderName": "01_struct",
      "fileName": "emp.json",
      "schemaName": "dbo",
      "tableName": "tgt_emp_json"
    },
    {
      "folderName": "01_struct",
      "fileName": "emp.xml",
      "schemaName": "dbo",
      "tableName": "tgt_emp_xml"
    }
  ]
}
```

The file uses lowercase property names. Use those names consistently in all expressions: `fileName`, `folderName`, `schemaName`, and `tableName`.

## Pipeline Flow

```text
Lookup_parameter_file
        ↓
ForEach1 (each srcs_tgts item)
        ↓
Get_Metadata_of_file
        ↓
Switch2
        ├── csv  → Copy_csv
        ├── json → copy_json
        ├── xml  → copy_xml
        └── default → no action / unsupported file handling
```

A missing file produces an empty Switch value in the JSON supplied below, so no format case is selected and no copy activity runs.

## Build the Pipeline in Fabric

### 1. Create the pipeline and Lookup

1. In the Fabric workspace, open **Data Factory** and create a data pipeline named `Pipeline_Heterogeneous_Files_Routing`.
2. Add a **Lookup** activity and name it `Lookup_parameter_file`.
3. Configure its source as JSON, using the Lakehouse connection `lh_bronze`.
4. Set the Lakehouse root folder to `Files`, folder path to `config`, and file name to `parameterFileRouting.json`.
5. Test the Lookup and verify it returns `srcs_tgts`.

<img width="1050" height="422" alt="image" src="https://github.com/user-attachments/assets/7ac0c329-8a19-4381-b028-c80ef6347fe9" />


### 2. Add ForEach1

1. Add a **ForEach** activity named `ForEach1`.
2. Connect `Lookup_parameter_file` to `ForEach1` using a **Succeeded** dependency.
3. Set **Items** to:

```expression
@activity('Lookup_parameter_file').output.firstRow.srcs_tgts
```

4. Set sequential execution to `True`, as in the pipeline JSON.

<img width="527" height="183" alt="image" src="https://github.com/user-attachments/assets/917576eb-5b69-4256-aed4-139867fef5b6" />

### 3. Check each file with Get Metadata

Inside `ForEach1`, add a **Get Metadata** activity named `Get_Metadata_of_file`.

Configure its Binary dataset to use the `lh_bronze` Lakehouse, root folder `Files`, and dynamic location:

| Property | Expression |
|---|---|
| File name | `@item().fileName` |
| Folder path | `@item().folderName` |

Select these fields: `exists`, `itemType`, and `itemName`.

<img width="1140" height="461" alt="image" src="https://github.com/user-attachments/assets/8a924266-fe36-458b-a9a4-a184e8494067" />


### 4. Configure Switch2

Add a **Switch** activity named `Switch2` inside `ForEach1` and make it depend on `Get_Metadata_of_file` succeeding.

Set the Switch **On** expression to the expression used in the provided pipeline JSON:

```expression
@if(
    equals(activity('Get_Metadata_of_file').output.exists, true),
    toLower(last(split(activity('Get_Metadata_of_file').output.itemName, '.'))),
    ''
)
```

This produces `csv`, `json`, or `xml` for existing files. When a file is missing, it produces an empty string, which matches none of the explicit cases; the Switch default branch runs (empty in the supplied JSON).


<img width="1538" height="443" alt="image" src="https://github.com/user-attachments/assets/e4b293a8-db6d-4551-ac2f-41a5ed84faca" />

### 5. Configure the CSV case

The `csv` case runs `Copy_csv`.

**Source**

- Source type: Delimited Text.
- Lakehouse connection: `lh_bronze`, root folder `Files`.
- Folder path: `@item().folderName`.
- File name: `@item().fileName`.
- Column delimiter: comma.
- Escape character: backslash.
- First row as header: enabled.
- Quote character: double quote.

  <img width="1062" height="576" alt="image" src="https://github.com/user-attachments/assets/e401ead7-9f8d-42ac-8016-6f13fb79275b" />


**Sink**

- Sink type: Lakehouse Table, root folder `Tables`.
- Schema: `@item().schemaName`.
- Table: `@item().tableName`.
- Table action: `Append`.
- Translator type conversion: enabled; allow data truncation; do not treat Boolean as Number.

This case handles all three CSV mappings: accounts payable, accounts receivable, and general ledger.
<img width="1001" height="333" alt="image" src="https://github.com/user-attachments/assets/a0afa6bb-2896-4cb0-b437-e614672f1148" />


### 6. Configure the JSON case

The `json` case runs `copy_json`.

**Source**

- Source type: JSON.
- Lakehouse connection: `lh_bronze`, root folder `Files`.
- Folder path: `@item().folderName`.
- File name: `@item().fileName`.

  <img width="1024" height="574" alt="image" src="https://github.com/user-attachments/assets/e50c17ed-3ecd-42ac-bc80-f0b43ebf0199" />


**Sink**

- Sink type: Lakehouse Table, root folder `Tables`.
- Schema: `@item().schemaName`.
- Table: `@item().tableName`.
- Table action: `Append`.
- Translator type conversion: enabled; array and struct values are not forced to strings; flattened column delimiter is `.`.

This case loads `01_struct/emp.json` into `dbo.tgt_emp_json`.

### 7. Configure the XML case

The `xml` case runs `copy_xml`.

**Source**

- Source type: XML.
- Lakehouse connection: `lh_bronze`, root folder `Files`.
- Folder path: `@item().folderName`.
- File name: `@item().fileName`.
- Validation mode: `none`.
- Namespaces: enabled.
<img width="1055" height="585" alt="image" src="https://github.com/user-attachments/assets/1c319c12-09f7-4d43-8a4a-53d821ef59c5" />


**Sink**

- Sink type: Lakehouse Table, root folder `Tables`.
- Schema: `@item().schemaName`.
- Table: `@item().tableName`.
- Table action: `Append`.
- Translator type conversion: enabled; array and struct values are not forced to strings; flattened column delimiter is `.`.

This case loads `01_struct/emp.xml` into `dbo.tgt_emp_xml`.

## Routing Matrix for the Supplied Configuration

| Source folder | File | Switch value | Target schema | Target table |
|---|---|---|---|---|
| `01_struct/ap` | `accounts_payable.csv` | `csv` | `ap` | `accounts_payable` |
| `01_struct/ar` | `accounts_receivable.csv` | `csv` | `ar` | `accounts_receivable` |
| `01_struct/gl` | `general_ledger.csv` | `csv` | `gl` | `general_ledger` |
| `01_struct` | `emp.json` | `json` | `dbo` | `tgt_emp_json` |
| `01_struct` | `emp.xml` | `xml` | `dbo` | `tgt_emp_xml` |

## Validation and Run

1. Confirm the configuration file is present at the Lakehouse path configured in the Lookup.
2. Confirm all five source files are present under their listed folders in the Lakehouse `Files` area.
3. Run

<img width="1593" height="639" alt="image" src="https://github.com/user-attachments/assets/5d56763e-2223-44ca-b54e-eaf5bf7d81ef" />



## Pipeline JSON Reference

<details>
<summary>Click to expand the pipeline JSON</summary>

```json
{
  "name": "Pipeline_Heterogeneous_Files_Routing",
  "objectId": "373f0118-33bd-4625-8356-51f7d85ea2a6",
  "properties": {
    "activities": [
      {
        "name": "Lookup_parameter_file",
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
            "type": "JsonSource",
            "storeSettings": {
              "type": "LakehouseReadSettings",
              "recursive": true,
              "enablePartitionDiscovery": false
            },
            "formatSettings": {
              "type": "JsonReadSettings"
            }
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
            "type": "Json",
            "typeProperties": {
              "location": {
                "type": "LakehouseLocation",
                "fileName": "parameterFileRouting.json",
                "folderPath": "config"
              }
            },
            "schema": {}
          }
        }
      },
      {
        "name": "ForEach1",
        "type": "ForEach",
        "dependsOn": [
          {
            "activity": "Lookup_parameter_file",
            "dependencyConditions": ["Succeeded"]
          }
        ],
        "typeProperties": {
          "items": {
            "value": "@activity('Lookup_parameter_file').output.firstRow.srcs_tgts",
            "type": "Expression"
          },
          "isSequential": true,
          "activities": [
            {
              "name": "Get_Metadata_of_file",
              "type": "GetMetadata",
              "dependsOn": [],
              "policy": {
                "timeout": "0.12:00:00",
                "retry": 0,
                "retryIntervalInSeconds": 30,
                "secureOutput": false,
                "secureInput": false
              },
              "typeProperties": {
                "fieldList": ["exists", "itemType", "itemName"],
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
                        "value": "@item().fileName",
                        "type": "Expression"
                      },
                      "folderPath": {
                        "value": "@item().folderName",
                        "type": "Expression"
                      }
                    }
                  }
                },
                "storeSettings": {
                  "type": "AzureBlobStorageReadSettings",
                  "recursive": true,
                  "enablePartitionDiscovery": false
                },
                "formatSettings": {
                  "type": "BinaryReadSettings"
                }
              }
            },
            {
              "name": "Switch2",
              "type": "Switch",
              "dependsOn": [
                {
                  "activity": "Get_Metadata_of_file",
                  "dependencyConditions": ["Succeeded"]
                }
              ],
              "typeProperties": {
                "on": {
                  "value": "@if(\n    equals(activity('Get_Metadata_of_file').output.exists,true),\n    toLower(last(split(activity('Get_Metadata_of_file').output.itemName,'.'))),\n    ''\n)\n",
                  "type": "Expression"
                },
                "cases": [
                  {
                    "value": "csv",
                    "activities": [
                      {
                        "name": "Copy_csv",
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
                              "type": "AzureBlobStorageReadSettings",
                              "recursive": true,
                              "enablePartitionDiscovery": false
                            },
                            "formatSettings": {
                              "type": "DelimitedTextReadSettings"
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
                              "type": "DelimitedText",
                              "typeProperties": {
                                "location": {
                                  "type": "LakehouseLocation",
                                  "fileName": {
                                    "value": "@item().fileName",
                                    "type": "Expression"
                                  },
                                  "folderPath": {
                                    "value": "@item().folderName",
                                    "type": "Expression"
                                  }
                                },
                                "columnDelimiter": ",",
                                "escapeChar": "\\",
                                "firstRowAsHeader": true,
                                "quoteChar": "\""
                              },
                              "schema": []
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
                                "schema": {
                                  "value": "@item().schemaName",
                                  "type": "Expression"
                                },
                                "table": {
                                  "value": "@item().tableName",
                                  "type": "Expression"
                                }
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
                    ]
                  },
                  {
                    "value": "json",
                    "activities": [
                      {
                        "name": "copy_json",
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
                            "type": "JsonSource",
                            "storeSettings": {
                              "type": "LakehouseReadSettings",
                              "recursive": true,
                              "enablePartitionDiscovery": false
                            },
                            "formatSettings": {
                              "type": "JsonReadSettings"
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
                              "type": "Json",
                              "typeProperties": {
                                "location": {
                                  "type": "LakehouseLocation",
                                  "fileName": {
                                    "value": "@item().FileName",
                                    "type": "Expression"
                                  },
                                  "folderPath": {
                                    "value": "@item().FolderName",
                                    "type": "Expression"
                                  }
                                }
                              },
                              "schema": {}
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
                                "schema": {
                                  "value": "@item().schemaName",
                                  "type": "Expression"
                                },
                                "table": {
                                  "value": "@item().tableName",
                                  "type": "Expression"
                                }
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
                    ]
                  },
                  {
                    "value": "xml",
                    "activities": [
                      {
                        "name": "copy_xml",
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
                            "type": "XmlSource",
                            "storeSettings": {
                              "type": "LakehouseReadSettings",
                              "recursive": true,
                              "enablePartitionDiscovery": false
                            },
                            "formatSettings": {
                              "type": "XmlReadSettings",
                              "validationMode": "none",
                              "namespaces": true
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
                              "type": "Xml",
                              "typeProperties": {
                                "location": {
                                  "type": "LakehouseLocation",
                                  "fileName": {
                                    "value": "@item().FileName",
                                    "type": "Expression"
                                  },
                                  "folderPath": {
                                    "value": "@item().FolderName",
                                    "type": "Expression"
                                  }
                                }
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
                                "schema": {
                                  "value": "@item().schemaName",
                                  "type": "Expression"
                                },
                                "table": {
                                  "value": "@item().tableName",
                                  "type": "Expression"
                                }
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
                    ]
                  }
                ],
                "defaultActivities": []
              }
            }
          ]
        }
      }
    ]
  }
}
```

</details>
