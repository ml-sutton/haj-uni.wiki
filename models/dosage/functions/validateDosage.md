# Function: validateDosage()

> **validateDosage**(`data`): `object`

Defined in: [models/dosage.ts:84](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/models/dosage.ts#L84)

Parses and validates unknown input as a [Dosage](../type-aliases/Dosage.md).

## Parameters

### data

`unknown`

Raw dosage object from storage.

## Returns

A validated [Dosage](../type-aliases/Dosage.md).

### amount

> **amount**: `number`

### doses

> **doses**: `object`[]

### frequencyDays

> **frequencyDays**: `number`

### id

> **id**: `string`

### notes

> **notes**: `string` \| `null`

### timesOfDay

> **timesOfDay**: `object`[]

All clock times each period when this amount applies (e.g. morning + evening).

### unit

> **unit**: `"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"` = `unitSchema`

## Throws

When validation fails.
