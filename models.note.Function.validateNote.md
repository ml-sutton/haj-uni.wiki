# Function: validateNote()

> **validateNote**(`data`): `object`

Defined in: [models/note.ts:28](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/models/note.ts#L28)

Parses and validates unknown input as a [Note](../wiki/models.note.TypeAlias.Note).

## Parameters

### data

`unknown`

Raw note object from storage.

## Returns

`object`

A validated [Note](../wiki/models.note.TypeAlias.Note).

### body

> **body**: `string`

### createdAt

> **createdAt**: `string`

### id

> **id**: `string`

### title

> **title**: `string`

## Throws

When validation fails.
