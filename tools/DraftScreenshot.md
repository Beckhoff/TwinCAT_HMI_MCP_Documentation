# DraftScreenshot

Renders a layout mockup as a screenshot. Pass planned grids and controls to preview the layout BEFORE creating them; called without controls it draws the page as built, which verifies a layout. A content page is laid out at the width of the Region that shows it on Desktop.view; the response names that width and every grid cell width, and flags controls wider than their cell and controls that overlap.

## General information

|  |  |
| - | - |
| Tool | `DraftScreenshot` |
| Group | Designer and project tools |
| Effect | Reads only |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `grids` | array of object | no |  | Planned Grid containers to preview. |
| `grids[].id` | string | yes |  |  |
| `grids[].gridTemplateColumns` | string | yes |  | CSS column tracks, e.g. "1fr 1fr". |
| `grids[].top` | integer | no |  | Vertical position in px. |
| `controls` | array of object | no |  | Planned controls to preview. Same format as CreateControls items. |
| `controls[].controlType` | string | yes |  |  |
| `controls[].id` | string | yes |  |  |
| `controls[].label` | string | no |  |  |
| `controls[].top` | integer | yes |  | Top position in px. REQUIRED. |
| `controls[].left` | integer | no |  |  |
| `controls[].width` | integer | no |  |  |
| `controls[].height` | integer | no |  |  |
| `controls[].parent` | string | no |  | Grid id |
| `controls[].gridColumn` | string | no |  |  |
| `controls[].gridRow` | string | no |  | Row line counted from 1, for multi-row grids. |
| `targetPartial` | string | no |  | Target page to open and edit before executing the tool, e.g. Desktop.view or Settings.content |
| `width` | integer | no |  | Width in px the page is shown at. Omit it: Desktop.view uses the designer viewport, and a content page the Region that shows it (800 when that Region is not known). |
| `widths` | array of integer | no |  | Several widths to lay the page out at in one call, e.g. [800, 1024, 1280]: one report per width, the picture of the widest. A plan is sound only when every width reports no overlap and nothing wider than its cell; a page-level grid is never narrower than 800 px. |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "grids": {
            "type": "array",
            "description": "Planned Grid containers to preview.",
            "items": {
                "type": "object",
                "properties": {
                    "id": {
                        "type": "string"
                    },
                    "gridTemplateColumns": {
                        "type": "string",
                        "description": "CSS column tracks, e.g. \"1fr 1fr\"."
                    },
                    "top": {
                        "type": "integer",
                        "description": "Vertical position in px."
                    }
                },
                "required": [
                    "id",
                    "gridTemplateColumns"
                ]
            }
        },
        "controls": {
            "type": "array",
            "description": "Planned controls to preview. Same format as CreateControls items.",
            "items": {
                "type": "object",
                "properties": {
                    "controlType": {
                        "type": "string"
                    },
                    "id": {
                        "type": "string"
                    },
                    "label": {
                        "type": "string"
                    },
                    "top": {
                        "type": "integer",
                        "description": "Top position in px. REQUIRED."
                    },
                    "left": {
                        "type": "integer"
                    },
                    "width": {
                        "type": "integer"
                    },
                    "height": {
                        "type": "integer"
                    },
                    "parent": {
                        "type": "string",
                        "description": "Grid id"
                    },
                    "gridColumn": {
                        "type": "string"
                    },
                    "gridRow": {
                        "type": "string",
                        "description": "Row line counted from 1, for multi-row grids."
                    }
                },
                "required": [
                    "controlType",
                    "id",
                    "top"
                ]
            }
        },
        "targetPartial": {
            "type": "string",
            "description": "Target page to open and edit before executing the tool, e.g. Desktop.view or Settings.content"
        },
        "width": {
            "type": "integer",
            "minimum": 1,
            "description": "Width in px the page is shown at. Omit it: Desktop.view uses the designer viewport, and a content page the Region that shows it (800 when that Region is not known)."
        },
        "widths": {
            "type": "array",
            "items": {
                "type": "integer",
                "minimum": 1
            },
            "maxItems": 6,
            "description": "Several widths to lay the page out at in one call, e.g. [800, 1024, 1280]: one report per width, the picture of the widest. A plan is sound only when every width reports no overlap and nothing wider than its cell; a page-level grid is never narrower than 800 px."
        }
    },
    "required": [],
    "additionalProperties": false
}
```
