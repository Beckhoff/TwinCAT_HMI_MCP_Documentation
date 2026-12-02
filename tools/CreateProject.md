# CreateProject

Creates a TwinCAT HMI project with the HMI engineering's own New Project, in the Visual Studio or XAE Shell this server runs under, else any running one: &lt;location>/&lt;name>/&lt;name>.hmiproj, into the open solution when it has one, restored and opened in the designer. "TwinCAT HMI Framework Project (TypeScript)" creates &lt;name>.hmiextproj instead, a project for Framework controls that ships one control to start from; it has no HMI server and no designer. A "TwinCAT HMI Server Extension" template creates the server extension project &lt;name> in the solution folder, or loads the existing one, for the extension generator to write with its own file tools; location is not used. With no Visual Studio running one is started, and the response asks to call again; in the TwinCAT IDE the response names its own createProject tool to use instead.

## General information

|  |  |
| - | - |
| Tool | `CreateProject` |
| Group | Designer and project tools |
| Effect | Adds or changes, never deletes |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `template` | string: `TwinCAT HMI Project`, `TwinCAT HMI Framework Project (TypeScript)`, `TwinCAT HMI Server Extension (Node.js/TypeScript)`, `TwinCAT HMI Server Extension (C#/.NET)` | yes |  | The project template: an HMI project for pages and PLC variables, a Framework project only when the user asks for a Framework project of its own; a Framework control alone goes into the HMI project. A Server Extension template only for the extension generator, with the extension's name as name. |
| `name` | string | yes |  | Project name, also its folder and file name, e.g. Demo. |
| `location` | string | no |  | Absolute local directory the project folder is created in (a drive path on Windows); network shares are refused. Omit it unless the user names a folder. With a saved solution open, Visual Studio puts it into that solution's folder whatever is given here, as its New Project does; the response says so. A Visual Studio without a saved solution needs a location. |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "template": {
            "type": "string",
            "enum": [
                "TwinCAT HMI Project",
                "TwinCAT HMI Framework Project (TypeScript)",
                "TwinCAT HMI Server Extension (Node.js/TypeScript)",
                "TwinCAT HMI Server Extension (C#/.NET)"
            ],
            "description": "The project template: an HMI project for pages and PLC variables, a Framework project only when the user asks for a Framework project of its own; a Framework control alone goes into the HMI project. A Server Extension template only for the extension generator, with the extension's name as name."
        },
        "name": {
            "type": "string",
            "description": "Project name, also its folder and file name, e.g. Demo."
        },
        "location": {
            "type": "string",
            "description": "Absolute local directory the project folder is created in (a drive path on Windows); network shares are refused. Omit it unless the user names a folder. With a saved solution open, Visual Studio puts it into that solution's folder whatever is given here, as its New Project does; the response says so. A Visual Studio without a saved solution needs a location."
        }
    },
    "required": [
        "template",
        "name"
    ],
    "additionalProperties": false
}
```
