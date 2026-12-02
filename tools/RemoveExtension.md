# RemoveExtension

Remove an extension from the HMI server: disable it, wait for it to unload, delete its files and its registration. In an engineering the files are its project folder: its project leaves the solution and the HMI project's references with it, and the response says what the user still removes in the IDE. Refuses the extensions the server requires.

## General information

|  |  |
| - | - |
| Tool | `RemoveExtension` |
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
