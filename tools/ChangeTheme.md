# ChangeTheme

Changes the current theme.

## General information

|  |  |
| - | - |
| Tool | `ChangeTheme` |
| Group | Designer and project tools |
| Effect | Adds or changes, never deletes |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `theme` | string: `Base`, `Base-Dark` | yes |  |  |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "theme": {
            "type": "string",
            "enum": [
                "Base",
                "Base-Dark"
            ]
        }
    },
    "required": [
        "theme"
    ],
    "additionalProperties": false
}
```
