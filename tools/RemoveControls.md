# RemoveControls

Removes controls from the specified page. Use for intentional removal, replacing a section, or moving controls to another parent/Grid cell. To change a control's props or geometry, call UpdateControls instead; only a new type, parent or grid cell takes a removal here and a CreateControls in a separate call. Removal is scoped to targetPartial.

## General information

|  |  |
| - | - |
| Tool | `RemoveControls` |
| Group | Designer and project tools |
| Effect | Can change or delete existing data; the host can ask before it runs |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `targetPartial` | string | no |  | Target page to open and edit before executing the tool, e.g. Desktop.view or Settings.content |
| `ids` | array of string | yes |  |  |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "targetPartial": {
            "type": "string",
            "description": "Target page to open and edit before executing the tool, e.g. Desktop.view or Settings.content"
        },
        "ids": {
            "type": "array",
            "items": {
                "type": "string",
                "description": "Id of the item to remove. Use * to remove all controls."
            }
        }
    },
    "required": [
        "ids"
    ],
    "additionalProperties": false
}
```
