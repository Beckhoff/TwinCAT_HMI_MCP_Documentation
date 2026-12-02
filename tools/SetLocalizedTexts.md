# SetLocalizedTexts

Adds, changes or removes texts in the project's existing .localization files, one file per locale, and leaves every other key as it is. A control shows a text in the language the user picks when it binds it as "%l%&lt;Key>%/l%" (e.g. "label": "%l%Title%/l%" on a Button or PageTitle, "data-tchmi-text": "%l%Title%/l%" on a TextBlock, in CreateControls) - never invent another tag. A locale the project has no file for is named in the response with the ones it has; create it with CreateProjectFile "Localization/&lt;locale>.localization" first.

## General information

|  |  |
| - | - |
| Tool | `SetLocalizedTexts` |
| Group | Designer and project tools |
| Effect | Can change or delete existing data; the host can ask before it runs |

## Parameters

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `texts` | object | no |  | Locale, as the file's "locale" names it (e.g. "en", "de"), to an object of key to text, e.g. {"en": {"Title": "Overview"}, "de": {"Title": "Übersicht"}}. Give every key in every locale the HMI offers. A key has no %. |
| `remove` | array of string | no |  | Keys to delete from every locale, exactly as written (case-sensitive), e.g. ["OldTitle"]. A control still binding one shows the key itself. |

## JSON schema

```json
{
    "type": "object",
    "properties": {
        "texts": {
            "type": "object",
            "description": "Locale, as the file's \"locale\" names it (e.g. \"en\", \"de\"), to an object of key to text, e.g. {\"en\": {\"Title\": \"Overview\"}, \"de\": {\"Title\": \"Übersicht\"}}. Give every key in every locale the HMI offers. A key has no %.",
            "additionalProperties": {
                "type": "object",
                "additionalProperties": {
                    "type": "string"
                }
            }
        },
        "remove": {
            "type": "array",
            "description": "Keys to delete from every locale, exactly as written (case-sensitive), e.g. [\"OldTitle\"]. A control still binding one shows the key itself.",
            "items": {
                "type": "string"
            }
        }
    },
    "additionalProperties": false
}
```
