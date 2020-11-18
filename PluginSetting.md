# PluginSetting
PluginSetting - is a base class for all plugin settings fields. It contains required methods for all fields, defines global methods for plugin settigns management.
## Prototype
```ts
class PluginSetting implements WebJsonable
```

## Fields
| Name           | Access    | Type                            | Description                                                                            |
|----------------|-----------|---------------------------------|----------------------------------------------------------------------------------------|
| ___type___     | _private_ | __string__                      | The type of a field. Fills automatically when you creating a field with derived class. |
| ___name___     | _public_  | ___readonly_ string__           | The key value of the field. Field input value will be saved with that name.            |
| ___label___    | _public_  | ___readonly_ string__           | Label - is a nice name of the variable for the UI.                                     |
| ___id___       | _public_  | ___readonly_ string \| number__ | Custom id for user needs.                                                              |
| ___nullable___ | _public_  | ___readonly_ boolean__          | If true - field is not required.                                                       |
### Static
| Name             | Access   | Type         | Description                                         |
|------------------|----------|--------------|-----------------------------------------------------|
| ___types___      | _public_ | __string[]__ | Available field types. Used for validation.         |
| ___nameRegExp___ | _public_ | __RegExp__   | Regular expression for ___name___ field validation. |

## Methods
### validateName()
```ts
public static validateName(input: any): boolean
```
> Function, designed to validate setting name.
### setType()
```ts
protected setType(type: string): void
```
Sets the type of the field.
### getType()
```ts
public getType(): string
```
Returns a type of the field.
### isValid()
```ts
isValid(): boolean
```
If validation has no errors will return true, else - false.
### getValidation()
```ts
public getValidation(): ValidationError
```
Returns validation error object.
### validatePayload()
```ts
public validatePayload(payload: any): any
```
Validates payload. If it is OK - function will return payload. If not - throw a Validation Error.
### getJSON()
```ts
public getJSON(): object
```
Returns serialized field.