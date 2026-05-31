# Function: validateDosage()

> **validateDosage**(`data`): `object`

Defined in: [models/dosage.ts:84](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/models/dosage.ts#L84)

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
