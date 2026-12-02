# ClearHMI

Clears the HMI project: the controls on Desktop.view, every .content page, every .css, .js and .ts carrying the 'TcHmi agent generated' line (whichever session wrote it) - a Framework control as its whole folder - and any other file CreateProjectFile created in this session. The project's own files are left alone.

## General information

|  |  |
| - | - |
| Tool | `ClearHMI` |
| Group | Designer and project tools |
| Effect | Can change or delete existing data; the host can ask before it runs |

## Parameters

None.

## JSON schema

```json
{
    "type": "object",
    "properties": {},
    "additionalProperties": false
}
```
