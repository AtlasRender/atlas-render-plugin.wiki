# BooleanField
## Overview
__BooleanField__ - class, designed to allow user to add switchers or simple boolean consitions to plugin settigns.

## Spec
| Property    | Type                   | Required | Description                                                       |
|-------------|------------------------|----------|-------------------------------------------------------------------|
| __type__    | ___"boolean"___        | _Yes_    | The type of a field.                                              |
| __name__    | ___string___           | _Yes_    | The variable name. Used to identify field.                        |
| __label__   | ___string___           | _Yes_    | Label will be displayed in the interface. Nice name of the field. |
| __default__ | ___boolean___          |          | Default value of the field.                                       |
| __id__      | ___number \| string___ |          | Custom identifier. Not used in validation.                        |