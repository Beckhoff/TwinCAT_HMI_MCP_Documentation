# ExecuteApiRequest

Reads, writes and calls HMI server symbols: a variable's value ({"symbol": "PLC1.MAIN.nCount"} reads it, with "writeValue" it is written), a function such as ListEvents or Diagnostics, or an extension's config. Several commands go in one request, e.g. 'Get all active alarms', 'List events', 'Show diagnostics'.

## General information

|  |  |
| - | - |
| Tool | `ExecuteApiRequest` |
| Group | Designer and project tools |
| Effect | Can change or delete existing data; the host can ask before it runs |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `request` | object | yes |  |  |
| `request.requestType` | string | no |  |  |
| `request.commands` | array of object | yes |  | Array of HMI Server command objects. |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "request": {
            "type": "object",
            "properties": {
                "requestType": {
                    "type": "string"
                },
                "commands": {
                    "type": "array",
                    "description": "Array of HMI Server command objects.",
                    "items": {
                        "type": "object",
                        "additionalProperties": true
                    }
                }
            },
            "required": [
                "commands"
            ]
        }
    },
    "required": [
        "request"
    ],
    "additionalProperties": false
}
```
