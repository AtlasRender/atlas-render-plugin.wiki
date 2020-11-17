# StringField
## Overview
__StringField__ is a class, designed to allow user to create custom srting plugin settings.

## Spec
| Property    | Type                   | Required | Description                                                       |
|-------------|------------------------|----------|-------------------------------------------------------------------|
| __type__    | ___"float"___          | _Yes_    | The type of a field.                                              |
| __name__    | ___string___           | _Yes_    | The variable name. Used to identify field.                        |
| __label__   | ___string___           | _Yes_    | Label will be displayed in the interface. Nice name of the field. |
| __min__     | ___number___           |          | Minimal available string length.                                  |
| __max__     | ___number___           |          | Maximal available string length.                                  |
| __default__ | ___number___           |          | Default string value of the field.                                |
| __id__      | ___number \| string___ |          | Custom identifier. Not used in validation.                        |