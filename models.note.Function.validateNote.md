# Function: validateNote()

> **validateNote**(`data`): `object`

Defined in: [models/note.ts:28](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/models/note.ts#L28)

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
