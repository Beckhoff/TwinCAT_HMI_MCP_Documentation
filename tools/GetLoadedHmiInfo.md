# GetLoadedHmiInfo

Gets information about the currently loaded HMI project: the controls on a page, the project's content pages, the theme and whether AccordionNavigation/Header are available. Use this before editing existing controls or choosing navigation.

## General information

|  |  |
| - | - |
| Tool | `GetLoadedHmiInfo` |
| Group | Designer and project tools |
| Effect | Reads only |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `targetPartial` | string | no |  | Target page to open and edit before executing the tool, e.g. Desktop.view or Settings.content |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "targetPartial": {
            "type": "string",
            "description": "Target page to open and edit before executing the tool, e.g. Desktop.view or Settings.content"
        }
    },
    "additionalProperties": false
}
```
