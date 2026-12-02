# RemoveProjectFile

Deletes a project file: a .content page, .view, .css, .js, .ts or any other file in the project. Removing a Function's .js removes its .function.json descriptor too, so the project is not left naming a file that is gone. Desktop.view cannot be removed - clear its controls with RemoveControls instead.

## General information

|  |  |
| - | - |
| Tool | `RemoveProjectFile` |
| Group | Designer and project tools |
| Effect | Can change or delete existing data; the host can ask before it runs |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `targetPartial` | string | yes |  | Project-relative path of the file to remove, e.g. Styles/Background.css or Pages/Overview.content. |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "targetPartial": {
            "type": "string",
            "description": "Project-relative path of the file to remove, e.g. Styles/Background.css or Pages/Overview.content."
        }
    },
    "required": [
        "targetPartial"
    ],
    "additionalProperties": false
}
```
