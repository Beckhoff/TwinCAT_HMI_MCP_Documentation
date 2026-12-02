# CreateControls

Creates controls on a page or inside a Grid column. Each item gives a control 'name', layout (top/left/width/height) and a 'props' object with control-specific settings. Core controls are documented in the agent prompt; call DescribeControl for charts, tabular grids, and installed extra controls to learn their props. To change an existing control, call UpdateControls. Always provide targetPartial to select the page. Batch all controls for one Grid cell/section in one call. Calls on the designer run one at a time: parallel calls are queued, so send the calls for one page one after another rather than in parallel.

## General information

|  |  |
| - | - |
| Tool | `CreateControls` |
| Group | Designer and project tools |
| Effect | Adds or changes, never deletes |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `controls` | array of object | yes |  | Array of controls to create. |
| `controls[].controlType` | string: `Button`, `Image`, `ToggleSwitch`, `TextBlock`, `ComboBox`, `TextBox`, `SpinBoxInput`, `Gauge`, `PageTitle`, `SectionTitle`, `TrendLineChart`, `BarChart`, `PieChart`, `EventGrid`, `AuditTrailGrid`, `DataGrid`, `Region`, `AccordionNavigation`, `Header` | yes |  | Control type to create. |
| `controls[].id` | string | yes |  | Unique id |
| `controls[].parent` | string | no |  | Id of a parent Grid when placed inside a grid cell. |
| `controls[].gridColumn` | string | no |  | Grid column line counted from 1, e.g. "2"; "1 / 3" spans two columns. |
| `controls[].gridRow` | string | no |  | Grid row line counted from 1, default "1". |
| `controls[].top` | integer | yes |  | Top position in px (on page, or inside the grid column). REQUIRED. First control in a section uses top: 0; each next control uses previous top + previous height + 8 (gap). A control placed on an Image drawing or a card takes its y on it instead. |
| `controls[].left` | integer | no |  | Left position in px (on page, or inside the grid column). Default 0: most controls in a grid column then sit at its 8 px padding, titles and gauges at 0; a gauge or chart on a card or drawing keeps its left and width. Used for an icon next to its title (icon left:8, title left: 8 + icon_width + 8), navigation buttons on Desktop.view and controls placed on an Image drawing or a card; sections side by side are Grid columns. Directly on a page it is stored as % of the page width; props "data-tchmi-left-unit": "px" keeps exact px. |
| `controls[].width` | integer | no |  | Width in px. Omit for full-width core controls (PageTitle, SectionTitle, Header, Region, EventGrid, TrendLineChart, BarChart, AuditTrailGrid, DataGrid). For installed/complex controls (e.g. FileExplorer, RecipeEdit) decide the size yourself and set it: span the page for a standalone control, else a specific px width. Omitting uses the control's natural size (call DescribeControl for defaultSize). Directly on a page it is stored as % of the page width; props "data-tchmi-width-unit": "px" keeps exact px. |
| `controls[].height` | integer | no |  | Height in px. For installed/complex controls (e.g. FileExplorer) decide the size yourself and set a tall height for a standalone control. Core control defaults if omitted: Button/ToggleSwitch/TextBox/SpinBoxInput/SectionTitle 40, TextBlock 28, Image 40, PageTitle 60, Gauge 200, TrendLineChart/BarChart 300, EventGrid/AuditTrailGrid/DataGrid 400, Header 96. A Region on a view fills it to the bottom and drops a height; on a content page it keeps one. Installed controls omitted use their natural size (call DescribeControl for defaultSize). |
| `controls[].props` | object | no |  | Control-specific properties (e.g. label, variable, icon, svg, javaScript, writeToSymbol, enumItems, variables). Core control props are documented in the agent prompt; call DescribeControl for charts, tabular grids, and installed extras. |
| `parent` | string | no |  | Id of the parent Grid container. Required when placing controls inside a Grid column. |
| `gridColumn` | string | no |  | Grid column line counted from 1, e.g. "2"; "1 / 3" spans two columns. |
| `gridRow` | string | no |  | Grid row line counted from 1, default "1". |
| `targetPartial` | string | yes |  | Target page to open and edit before executing the tool, e.g. Desktop.view or Settings.content |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "controls": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "controlType": {
                        "type": "string",
                        "enum": [
                            "Button",
                            "Image",
                            "ToggleSwitch",
                            "TextBlock",
                            "ComboBox",
                            "TextBox",
                            "SpinBoxInput",
                            "Gauge",
                            "PageTitle",
                            "SectionTitle",
                            "TrendLineChart",
                            "BarChart",
                            "PieChart",
                            "EventGrid",
                            "AuditTrailGrid",
                            "DataGrid",
                            "Region",
                            "AccordionNavigation",
                            "Header"
                        ],
                        "description": "Control type to create."
                    },
                    "id": {
                        "type": "string",
                        "description": "Unique id"
                    },
                    "parent": {
                        "type": "string",
                        "description": "Id of a parent Grid when placed inside a grid cell."
                    },
                    "gridColumn": {
                        "type": "string",
                        "description": "Grid column line counted from 1, e.g. \"2\"; \"1 / 3\" spans two columns."
                    },
                    "gridRow": {
                        "type": "string",
                        "description": "Grid row line counted from 1, default \"1\"."
                    },
                    "top": {
                        "type": "integer",
                        "minimum": 0,
                        "description": "Top position in px (on page, or inside the grid column). REQUIRED. First control in a section uses top: 0; each next control uses previous top + previous height + 8 (gap). A control placed on an Image drawing or a card takes its y on it instead."
                    },
                    "left": {
                        "type": "integer",
                        "minimum": 0,
                        "description": "Left position in px (on page, or inside the grid column). Default 0: most controls in a grid column then sit at its 8 px padding, titles and gauges at 0; a gauge or chart on a card or drawing keeps its left and width. Used for an icon next to its title (icon left:8, title left: 8 + icon_width + 8), navigation buttons on Desktop.view and controls placed on an Image drawing or a card; sections side by side are Grid columns. Directly on a page it is stored as % of the page width; props \"data-tchmi-left-unit\": \"px\" keeps exact px."
                    },
                    "width": {
                        "type": "integer",
                        "minimum": 0,
                        "description": "Width in px. Omit for full-width core controls (PageTitle, SectionTitle, Header, Region, EventGrid, TrendLineChart, BarChart, AuditTrailGrid, DataGrid). For installed/complex controls (e.g. FileExplorer, RecipeEdit) decide the size yourself and set it: span the page for a standalone control, else a specific px width. Omitting uses the control's natural size (call DescribeControl for defaultSize). Directly on a page it is stored as % of the page width; props \"data-tchmi-width-unit\": \"px\" keeps exact px."
                    },
                    "height": {
                        "type": "integer",
                        "minimum": 0,
                        "description": "Height in px. For installed/complex controls (e.g. FileExplorer) decide the size yourself and set a tall height for a standalone control. Core control defaults if omitted: Button/ToggleSwitch/TextBox/SpinBoxInput/SectionTitle 40, TextBlock 28, Image 40, PageTitle 60, Gauge 200, TrendLineChart/BarChart 300, EventGrid/AuditTrailGrid/DataGrid 400, Header 96. A Region on a view fills it to the bottom and drops a height; on a content page it keeps one. Installed controls omitted use their natural size (call DescribeControl for defaultSize)."
                    },
                    "props": {
                        "type": "object",
                        "additionalProperties": true,
                        "description": "Control-specific properties (e.g. label, variable, icon, svg, javaScript, writeToSymbol, enumItems, variables). Core control props are documented in the agent prompt; call DescribeControl for charts, tabular grids, and installed extras."
                    }
                },
                "required": [
                    "controlType",
                    "id",
                    "top"
                ]
            },
            "description": "Array of controls to create."
        },
        "parent": {
            "type": "string",
            "description": "Id of the parent Grid container. Required when placing controls inside a Grid column."
        },
        "gridColumn": {
            "type": "string",
            "description": "Grid column line counted from 1, e.g. \"2\"; \"1 / 3\" spans two columns."
        },
        "gridRow": {
            "type": "string",
            "description": "Grid row line counted from 1, default \"1\"."
        },
        "targetPartial": {
            "type": "string",
            "description": "Target page to open and edit before executing the tool, e.g. Desktop.view or Settings.content"
        }
    },
    "required": [
        "controls",
        "targetPartial"
    ],
    "additionalProperties": false
}
```
