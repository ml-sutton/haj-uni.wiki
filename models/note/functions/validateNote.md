# Function: validateNote()

> **validateNote**(`data`): `object`

Defined in: [models/note.ts:28](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/models/note.ts#L28)

Parses and validates unknown input as a [Note](../type-aliases/Note.md).

## Parameters

### data

`unknown`

Raw note object from storage.

## Returns

`object`

A validated [Note](../type-aliases/Note.md).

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
