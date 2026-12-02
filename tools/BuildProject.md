# BuildProject

Builds a project in the Visual Studio or XAE Shell that has it loaded, as its Build Project does. With no such IDE, and in the TwinCAT IDE, MSBuild builds it with the TwinCAT HMI build targets. A failed build returns its errors. A Framework project (.hmiextproj) that built is packed with its .nuspec into the Beckhoff NuGetPackages folder, at a version above those there; the response names it for NuGetPackage Install.

## General information

|  |  |
| - | - |
| Tool | `BuildProject` |
| Group | Designer and project tools |
| Effect | Adds or changes, never deletes |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `projectFile` | string | yes |  | Absolute path of the .hmiproj or .hmiextproj. |
| `configuration` | string: `Release`, `Debug` | no |  | Default Release. |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "projectFile": {
            "type": "string",
            "description": "Absolute path of the .hmiproj or .hmiextproj."
        },
        "configuration": {
            "type": "string",
            "enum": [
                "Release",
                "Debug"
            ],
            "description": "Default Release."
        }
    },
    "required": [
        "projectFile"
    ],
    "additionalProperties": false
}
```
