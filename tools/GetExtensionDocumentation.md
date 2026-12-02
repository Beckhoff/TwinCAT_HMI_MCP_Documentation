# GetExtensionDocumentation

Get reference information for an HMI server extension (domain). Returns the published documentation when available - an index of its symbols, config properties and type definitions, one page each - otherwise the extension's static symbol list (functions and config it provides). Call this before working with an unfamiliar extension, then once more with page for the entry you write, e.g. TcHmiAlarm alarmSymbols, TcHmiAuditTrail auditTrailSymbols.

## General information

|  |  |
| - | - |
| Tool | `GetExtensionDocumentation` |
| Group | Server tools |
| Effect | Reads only |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `domain` | string | yes |  | The extension domain name, e.g. ADS, TcHmiAlarm, TcHmiSrv. |
| `page` | string | no |  | One entry the documentation index links, by name (alarmSymbols) or link (properties/alarmSymbols.md): its sample request and JSON schema. |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "domain": {
            "type": "string",
            "description": "The extension domain name, e.g. ADS, TcHmiAlarm, TcHmiSrv."
        },
        "page": {
            "type": "string",
            "maxLength": 200,
            "description": "One entry the documentation index links, by name (alarmSymbols) or link (properties/alarmSymbols.md): its sample request and JSON schema."
        }
    },
    "required": [
        "domain"
    ],
    "additionalProperties": false
}
```
