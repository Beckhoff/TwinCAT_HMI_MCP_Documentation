# GetHistorizedData

Get the historic data of a variable with the tag 'historized'. Only use for variables, that have the historized tag in FindVariables! Example: to get all data from today for the symbol test call { "variable": "test", "start": "P1D", "end": "Latest" }

## General information

|  |  |
| - | - |
| Tool | `GetHistorizedData` |
| Group | Designer and project tools |
| Effect | Reads only |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `variable` | string | yes |  | Name of the variable to get the historic information, only works with variables that have the historized tag, e.g. MAIN.test {number, historized}. |
| `dataPointCount` | number | no | 20 | The amount of data points to get |
| `start` | string | no | First | Time of the first data point to return. ISO 8601 string or "First", e.g. "PT30S" or "PT1M", "First" |
| `end` | string | no | Latest | Time of the last data point to return. ISO 8601 string or "Latest". Examples: "PT30S", "PT1M" or "Latest" |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "variable": {
            "type": "string",
            "description": "Name of the variable to get the historic information, only works with variables that have the historized tag, e.g. MAIN.test {number, historized}."
        },
        "dataPointCount": {
            "type": "number",
            "default": 20,
            "description": "The amount of data points to get"
        },
        "start": {
            "type": "string",
            "default": "First",
            "description": "Time of the first data point to return. ISO 8601 string or \"First\", e.g. \"PT30S\" or \"PT1M\", \"First\""
        },
        "end": {
            "type": "string",
            "default": "Latest",
            "description": "Time of the last data point to return. ISO 8601 string or \"Latest\". Examples: \"PT30S\", \"PT1M\" or \"Latest\""
        }
    },
    "required": [
        "variable"
    ],
    "additionalProperties": false
}
```
