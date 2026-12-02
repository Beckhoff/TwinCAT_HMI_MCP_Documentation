# ShowContentPage

Opens a content page, a .view or Desktop.view in the editor. CreateControls, CreateGrid and RemoveControls open their page themselves, so only call this when the user asks to open one. Defaults to Desktop.view if no page is specified. Use this when the user says 'show the current page', 'open the page', or 'edit the current content page'.

## General information

|  |  |
| - | - |
| Tool | `ShowContentPage` |
| Group | Designer and project tools |
| Effect | Reads only |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `targetPartial` | string | no |  | Name of the content page to show, e.g. AlarmOverview.content. Defaults to Desktop.view. |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "targetPartial": {
            "type": "string",
            "description": "Name of the content page to show, e.g. AlarmOverview.content. Defaults to Desktop.view."
        }
    },
    "additionalProperties": false
}
```
