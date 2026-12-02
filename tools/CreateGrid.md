# CreateGrid

Creates a TcHmiGridContainer (framework 14.4+) that divides a page area into columns (and optionally multiple rows). The server sizes it: every row is as tall as the tallest child in the grid plus 10 px, so the grid is rows x (tallest child + 10 px) tall. Full width (100%%) with a minimum of 800px. Position vertically with 'top'. Multiple grids per page allowed. Place controls inside cells using CreateControls (one call per cell).

## General information

|  |  |
| - | - |
| Tool | `CreateGrid` |
| Group | Designer and project tools |
| Effect | Adds or changes, never deletes |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `id` | string | yes |  | Unique id |
| `gridTemplateColumns` | string | yes |  | Column widths as fr factors, e.g. "1fr 1fr" or "1fr 3fr". |
| `parent` | string | no |  | Id of an existing Grid to nest this grid in. Omit to place the grid on the page itself. The parent must already be on the page. |
| `top` | integer | yes |  | REQUIRED. Vertical position of the grid on the page in px. Multiple stacked grids must use different top values. E.g. 60 to start below a 60px PageTitle. |
| `height` | integer | no |  | Explicit height in px. Usually omit this — the server sizes the grid to rows x (tallest child + 10 px). |
| `stretchToBottom` | boolean | no |  | If true, grid stretches from its top position to the bottom of the page. Use for the navigation Grid that holds AccordionNavigation + Region. |
| `targetPartial` | string | yes |  | Target page to open and edit before executing the tool, e.g. Desktop.view or Settings.content |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "id": {
            "type": "string",
            "description": "Unique id"
        },
        "gridTemplateColumns": {
            "type": "string",
            "description": "Column widths as fr factors, e.g. \"1fr 1fr\" or \"1fr 3fr\"."
        },
        "parent": {
            "type": "string",
            "description": "Id of an existing Grid to nest this grid in. Omit to place the grid on the page itself. The parent must already be on the page."
        },
        "top": {
            "type": "integer",
            "minimum": 0,
            "description": "REQUIRED. Vertical position of the grid on the page in px. Multiple stacked grids must use different top values. E.g. 60 to start below a 60px PageTitle."
        },
        "height": {
            "type": "integer",
            "minimum": 0,
            "description": "Explicit height in px. Usually omit this — the server sizes the grid to rows x (tallest child + 10 px)."
        },
        "stretchToBottom": {
            "type": "boolean",
            "description": "If true, grid stretches from its top position to the bottom of the page. Use for the navigation Grid that holds AccordionNavigation + Region."
        },
        "targetPartial": {
            "type": "string",
            "description": "Target page to open and edit before executing the tool, e.g. Desktop.view or Settings.content"
        }
    },
    "required": [
        "id",
        "gridTemplateColumns",
        "top",
        "targetPartial"
    ],
    "additionalProperties": false
}
```
