# GetServerConfigProperty

Find a config property for a given query and return its full path, schema, and current runtime value in one call. Use this to read or inspect any HMI server config section (e.g. endpoints, users, extensions).

## General information

|  |  |
| - | - |
| Tool | `GetServerConfigProperty` |
| Group | Server tools |
| Effect | Reads only |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `domain` | string | yes | TcHmiSrv |  |
| `query` | string | yes |  | Describe the config property you are looking for. |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "domain": {
            "type": "string",
            "default": "TcHmiSrv"
        },
        "query": {
            "type": "string",
            "description": "Describe the config property you are looking for.",
            "maxLength": 4000
        }
    },
    "required": [
        "domain",
        "query"
    ],
    "additionalProperties": false
}
```
