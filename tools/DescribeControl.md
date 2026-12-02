# DescribeControl

Returns the props and binding field for a control type usable with CreateControls. Core controls are documented in the agent prompt; call this for charts, tabular grids, and installed extra controls to learn their exact props before creating them.

## General information

|  |  |
| - | - |
| Tool | `DescribeControl` |
| Group | Designer and project tools |
| Effect | Reads only |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `name` | string: `Button`, `Image`, `ToggleSwitch`, `TextBlock`, `ComboBox`, `TextBox`, `SpinBoxInput`, `Gauge`, `PageTitle`, `SectionTitle`, `TrendLineChart`, `BarChart`, `PieChart`, `EventGrid`, `AuditTrailGrid`, `DataGrid`, `Region`, `AccordionNavigation`, `Header` | yes |  | Control type to describe. |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "name": {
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
            "description": "Control type to describe."
        }
    },
    "required": [
        "name"
    ],
    "additionalProperties": false
}
```
