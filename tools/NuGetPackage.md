# NuGetPackage

Manages the NuGet packages of a TwinCAT HMI project, as the IDE's NuGet Package Manager does. action List shows what a project uses, with versions; Search what exists on the Beckhoff offline folder and nuget.org (Beckhoff.TwinCAT.HMI\* packages, newest versions, descriptions, license links; without a query it lists them all, as it does for a query nothing matches); Install adds a package or moves an installed one to another version; Uninstall removes one. When the engineering this server is attached to holds the project, it makes the change with its own NuGet and restores; with no IDE holding it, packages.config or the project file is edited and the engineering restores when it opens the project. Installing accepts the package's license and uninstalling removes it: only call those after the user confirmed the package and version.

## General information

|  |  |
| - | - |
| Tool | `NuGetPackage` |
| Group | Designer and project tools |
| Effect | Can change or delete existing data; the host can ask before it runs |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `action` | string: `List`, `Search`, `Install`, `Uninstall` | yes |  |  |
| `projectFile` | string | no |  | Absolute path of the .hmiproj or .hmiextproj; every action but Search needs it. |
| `packageId` | string | no |  | Install, Uninstall: the package id exactly as Search or List lists it. |
| `version` | string | no |  | Install: the exact version, e.g. 14.4.12. |
| `query` | string | no |  | Search: words of the package, e.g. charts or ResponsiveNavigation. |
| `includePrerelease` | boolean | no | false | Search: include prerelease versions. Default false. |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "action": {
            "type": "string",
            "enum": [
                "List",
                "Search",
                "Install",
                "Uninstall"
            ]
        },
        "projectFile": {
            "type": "string",
            "description": "Absolute path of the .hmiproj or .hmiextproj; every action but Search needs it."
        },
        "packageId": {
            "type": "string",
            "description": "Install, Uninstall: the package id exactly as Search or List lists it."
        },
        "version": {
            "type": "string",
            "description": "Install: the exact version, e.g. 14.4.12."
        },
        "query": {
            "type": "string",
            "description": "Search: words of the package, e.g. charts or ResponsiveNavigation.",
            "maxLength": 4000
        },
        "includePrerelease": {
            "type": "boolean",
            "description": "Search: include prerelease versions. Default false.",
            "default": false
        }
    },
    "required": [
        "action"
    ],
    "additionalProperties": false
}
```
