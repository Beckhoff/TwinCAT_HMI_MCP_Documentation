# GetCameraImage

Captures an image from an attached camera. Call this function if the user requests to analyze or see camera images. 

## General information

|  |  |
| - | - |
| Tool | `GetCameraImage` |
| Group | Designer and project tools |
| Effect | Reads only |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `cameraIdentifier` | string | yes |  | Variable containing the camera data that should be used. Use FindVariables to get a fitting variable. |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "cameraIdentifier": {
            "type": "string",
            "description": "Variable containing the camera data that should be used. Use FindVariables to get a fitting variable."
        }
    },
    "required": [
        "cameraIdentifier"
    ],
    "additionalProperties": false
}
```
