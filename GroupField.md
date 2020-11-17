# GroupField
## Overview
__GroupField__ - class, designed to allow user to group settings. It will optimize settings layout and made them more structured.

## Spec
| Property   | Type                   | Required | Description                                                       |
|------------|------------------------|----------|-------------------------------------------------------------------|
| __type__   | ___"group"___          | _Yes_    | The type of a field.                                              |
| __name__   | ___string___           | _Yes_    | The variable name. Used to identify field.                        |
| __label__  | ___string___           | _Yes_    | Label will be displayed in the interface. Nice name of the field. |
| __nested__ | ___PluginSetting[]___  | _Yes_    | Array of nested plugin setting fields.                            |
| __id__     | ___number \| string___ |          | Custom identifier. Not used in validation.                        |