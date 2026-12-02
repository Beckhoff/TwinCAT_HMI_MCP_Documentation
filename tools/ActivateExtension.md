# ActivateExtension

Activate the given extension and wait until it is initialized. Always call this function after generating an extension. In an engineering it takes the extension's Config.json and Schema.json from its project and completes them as the server needs (symbol visibility, the Node.js host settings), and refuses to start when a file of the project template (package.json, the lockfile, the project file, a build or NuGet file) changed. A first start installs the npm packages or builds the .NET project and can outlast one call: when the response says the extension is still starting or still building, call it again. On failure the response carries the output of the server and of npm or the TypeScript build, or the C# compiler's errors.

## General information

|  |  |
| - | - |
| Tool | `ActivateExtension` |
| Group | Server extension tools |
| Effect | Can change or delete existing data; the host can ask before it runs |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `extensionName` | string | yes |  |  |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "extensionName": {
            "type": "string"
        }
    },
    "required": [
        "extensionName"
    ],
    "additionalProperties": false
}
```
