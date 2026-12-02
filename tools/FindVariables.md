# FindVariables

Finds variable names that fit well to a users request. This should be used if the user does not provide specific variables for their query. Use a task-specific query; do not request all variables. Type information and a 'historized' tag are also returned, if available. Searched are the mapped symbols and the symbols of every installed server extension, which are named '&lt;extension>.&lt;symbol>' - query by the extension name to find the symbols of an extension that was just generated. If no mapped variable matches, relevant internal PLC variables are searched and a small matching set is mapped automatically. A query that is one exact path - 'PLC1.prg_HMI.refStationCtrl.In::Cmd::GetReady' below the mapped 'PLC1.prg_HMI.refStationCtrl.In', or the PLC path 'PLC1::prg_HMI::refStationCtrl::In::Cmd::GetReady' - maps that one symbol on its own (the parent mapping untouched), which a write needs where a '::' sub-path is refused. If not enough satisfactory results are returned you can try again one time with a different query. Returns the name and some type information of variables matching the query. To access the actual values for variables call ExecuteApiRequest or GetHistorizedData. For events and alarms also use ExecuteApiRequest.

## General information

|  |  |
| - | - |
| Tool | `FindVariables` |
| Group | Designer and project tools |
| Effect | Adds or changes, never deletes |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `query` | string | yes |  | Query to help find variables. Provide as much information as possible based on the users request. Add information based on the context if available, e.g. for which controls the variables will be used. Make sure to provide unique specifics that might help provide better results. Do not use broad queries such as 'all variables'. |
| `includeUnmapped` | boolean | no | false | Also search for unmapped PLC variables. Only set to true if the user explicitly asks for unmapped variables or if the initial search returned no results. |
| `pageIndex` | integer | no | 0 | Zero-based page index for paging through large result sets. Only if a result indicates more variables are available, call FindVariables again with the same query and the next pageIndex to retrieve the following page. Paging is exact for unmapped results but best-effort for ranked results, where boundaries may shift slightly between calls. |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "query": {
            "type": "string",
            "description": "Query to help find variables. Provide as much information as possible based on the users request. Add information based on the context if available, e.g. for which controls the variables will be used. Make sure to provide unique specifics that might help provide better results. Do not use broad queries such as 'all variables'.",
            "maxLength": 4000
        },
        "includeUnmapped": {
            "type": "boolean",
            "default": false,
            "description": "Also search for unmapped PLC variables. Only set to true if the user explicitly asks for unmapped variables or if the initial search returned no results."
        },
        "pageIndex": {
            "type": "integer",
            "default": 0,
            "description": "Zero-based page index for paging through large result sets. Only if a result indicates more variables are available, call FindVariables again with the same query and the next pageIndex to retrieve the following page. Paging is exact for unmapped results but best-effort for ranked results, where boundaries may shift slightly between calls."
        }
    },
    "required": [
        "query"
    ],
    "additionalProperties": false
}
```
