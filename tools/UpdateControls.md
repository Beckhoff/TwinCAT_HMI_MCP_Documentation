# UpdateControls

Changes props and geometry of controls already on a page, in place, in one call: each item names the control's id and only what changes - top/left/width/height and a 'props' object with the props CreateControls takes. The control keeps its place in its parent and everything the call does not name, such as the events, classes and access rights set in the designer; a javaScript, writeToSymbol or setRegionContent replaces the one of its kind written before (send the whole script) while press actions the user added stay, and a Button's icon follows an icon change. A new type, parent or grid cell is another control: RemoveControls it, then CreateControls it. Always provide targetPartial. Calls on the designer run one at a time: send the calls for one page one after another rather than in parallel.

## General information

|  |  |
| - | - |
| Tool | `UpdateControls` |
| Group | Designer and project tools |
| Effect | Can change or delete existing data; the host can ask before it runs |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `targetPartial` | string | yes |  | Target page to open and edit before executing the tool, e.g. Desktop.view or Settings.content |
| `controls` | array of object | yes |  |  |
| `controls[].id` | string | yes |  | Id of the control on the page |
| `controls[].top` | integer | no |  | New top position in px (on page, or inside the grid column). |
| `controls[].left` | integer | no |  | New left position in px (on page, or inside the grid column). Kept in the unit the control has; props "data-tchmi-left-unit": "px" switches a page control to exact px. |
| `controls[].width` | integer | no |  | New width in px. Kept in the unit the control has; props "data-tchmi-width-unit": "px" switches a page control to exact px. |
| `controls[].height` | integer | no |  | New height in px. |
| `controls[].props` | object | no |  | The props that change, as CreateControls takes them (e.g. label, variable, formatString, icon, svg, javaScript, writeToSymbol, enumItems, raw data-tchmi-\* attributes). |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "targetPartial": {
            "type": "string",
            "description": "Target page to open and edit before executing the tool, e.g. Desktop.view or Settings.content"
        },
        "controls": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "id": {
                        "type": "string",
                        "description": "Id of the control on the page"
                    },
                    "top": {
                        "type": "integer",
                        "minimum": 0,
                        "description": "New top position in px (on page, or inside the grid column)."
                    },
                    "left": {
                        "type": "integer",
                        "minimum": 0,
                        "description": "New left position in px (on page, or inside the grid column). Kept in the unit the control has; props \"data-tchmi-left-unit\": \"px\" switches a page control to exact px."
                    },
                    "width": {
                        "type": "integer",
                        "minimum": 0,
                        "description": "New width in px. Kept in the unit the control has; props \"data-tchmi-width-unit\": \"px\" switches a page control to exact px."
                    },
                    "height": {
                        "type": "integer",
                        "minimum": 0,
                        "description": "New height in px."
                    },
                    "props": {
                        "type": "object",
                        "additionalProperties": true,
                        "description": "The props that change, as CreateControls takes them (e.g. label, variable, formatString, icon, svg, javaScript, writeToSymbol, enumItems, raw data-tchmi-* attributes)."
                    }
                },
                "required": [
                    "id"
                ]
            }
        }
    },
    "required": [
        "controls",
        "targetPartial"
    ],
    "additionalProperties": false
}
```
