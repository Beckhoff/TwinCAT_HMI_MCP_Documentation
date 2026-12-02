# CreateProjectFile

Creates a project file and writes its content in one call. The kind of file follows the extension: a .content page (a new screen), .view, .css stylesheet, .js or .ts script. Every .css and .js outside Themes/ and a Function's folder is registered automatically - never write a &lt;link> or &lt;script> tag for one. A plain .js is an ES module, so its declarations are not callable from a control event; for that pass templateName "Function (JavaScript)". Fill a .content or .view with CreateControls on the same targetPartial. If the file already exists, the tool returns a message asking whether to overwrite; set overwrite=true only after the user has confirmed.

## General information

|  |  |
| - | - |
| Tool | `CreateProjectFile` |
| Group | Designer and project tools |
| Effect | Can change or delete existing data; the host can ask before it runs |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `targetPartial` | string | yes |  | Project-relative path of the file to create, e.g. Pages/Overview.content or Styles/Background.css. Mapped extensions: .content, .view, .css, .js, .ts, .html, .json, .xml, .txt, .theme, .localization. A language file is named after its locale, e.g. Localization/fr.localization, takes no content and gets its texts from SetLocalizedTexts. Subfolders are allowed; a leading slash, a drive letter and ".." are not. |
| `content` | string | no |  | Full content of the file. Leave it out to keep the template's own content. |
| `frameworkProject` | string | no |  | Absolute path of the .hmiproj, or of a Framework project's .hmiextproj, that holds a Framework control. The file is then written on disk into that control's folder (the one holding its Description.json), not through the designer: the control's .ts, .js, .html, .json or .css. content is required; overwrite: true replaces an existing file, e.g. one the Framework Control template stamped. |
| `templateName` | string | no |  | Item template to use instead of the one chosen from the extension; any other than these or an extension's own is refused. "Function (JavaScript)" or "Function (TypeScript)" creates a global function: the script plus the .function.json descriptor that lists it in the configuration window and the action wizard - a plain .js is never callable from a control. The prebuilt pages are "Dashboard", "Tiles", "Settings", "Events", "Events (responsive)", "EtherCAT Diagnostics", "EtherCAT Diagnostics (responsive)", "Big Picture", "Scrolling Breadcrumb", "Simple Container" and "LoginPage"; create one without content and add to it with CreateControls. The theme folders are "Theme", "Base Theme (BaseTemplate)", "Base Theme (WebNavigation)", "Base-Dark Theme (BaseTemplate)" and "Base-Dark Theme (WebNavigation)", also without content. "Framework Control (TypeScript)" creates a Framework control in the HMI project: the folder targetPartial names ("Gauge") with Gauge.ts, Template.html, Description.json and Style.css, without content; its files are then written with frameworkProject. |
| `width` | integer | no |  | With height: fixes a plain .content page's root to this canvas width in px - a fixed page for a picture (a drawing with curves or symbols, a photo). It is laid out in absolute px at that size and nothing on it stretches; a narrower Region scrolls it, a wider one shows it at that size. Use 1024 (a small tablet). Without either the page stretches to its Region's width. |
| `height` | integer | no |  | With width: the canvas height in px - a 768 px tablet below the 96 px header is 672. |
| `overwrite` | boolean | no | false | Replace an existing file. Only set to true after explicit user confirmation. |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "targetPartial": {
            "type": "string",
            "description": "Project-relative path of the file to create, e.g. Pages/Overview.content or Styles/Background.css. Mapped extensions: .content, .view, .css, .js, .ts, .html, .json, .xml, .txt, .theme, .localization. A language file is named after its locale, e.g. Localization/fr.localization, takes no content and gets its texts from SetLocalizedTexts. Subfolders are allowed; a leading slash, a drive letter and \"..\" are not."
        },
        "content": {
            "type": "string",
            "description": "Full content of the file. Leave it out to keep the template's own content.",
            "maxLength": 200000
        },
        "frameworkProject": {
            "type": "string",
            "description": "Absolute path of the .hmiproj, or of a Framework project's .hmiextproj, that holds a Framework control. The file is then written on disk into that control's folder (the one holding its Description.json), not through the designer: the control's .ts, .js, .html, .json or .css. content is required; overwrite: true replaces an existing file, e.g. one the Framework Control template stamped."
        },
        "templateName": {
            "type": "string",
            "description": "Item template to use instead of the one chosen from the extension; any other than these or an extension's own is refused. \"Function (JavaScript)\" or \"Function (TypeScript)\" creates a global function: the script plus the .function.json descriptor that lists it in the configuration window and the action wizard - a plain .js is never callable from a control. The prebuilt pages are \"Dashboard\", \"Tiles\", \"Settings\", \"Events\", \"Events (responsive)\", \"EtherCAT Diagnostics\", \"EtherCAT Diagnostics (responsive)\", \"Big Picture\", \"Scrolling Breadcrumb\", \"Simple Container\" and \"LoginPage\"; create one without content and add to it with CreateControls. The theme folders are \"Theme\", \"Base Theme (BaseTemplate)\", \"Base Theme (WebNavigation)\", \"Base-Dark Theme (BaseTemplate)\" and \"Base-Dark Theme (WebNavigation)\", also without content. \"Framework Control (TypeScript)\" creates a Framework control in the HMI project: the folder targetPartial names (\"Gauge\") with Gauge.ts, Template.html, Description.json and Style.css, without content; its files are then written with frameworkProject."
        },
        "width": {
            "type": "integer",
            "minimum": 1,
            "description": "With height: fixes a plain .content page's root to this canvas width in px - a fixed page for a picture (a drawing with curves or symbols, a photo). It is laid out in absolute px at that size and nothing on it stretches; a narrower Region scrolls it, a wider one shows it at that size. Use 1024 (a small tablet). Without either the page stretches to its Region's width."
        },
        "height": {
            "type": "integer",
            "minimum": 1,
            "description": "With width: the canvas height in px - a 768 px tablet below the 96 px header is 672."
        },
        "overwrite": {
            "type": "boolean",
            "description": "Replace an existing file. Only set to true after explicit user confirmation.",
            "default": false
        }
    },
    "required": [
        "targetPartial"
    ],
    "additionalProperties": false
}
```
