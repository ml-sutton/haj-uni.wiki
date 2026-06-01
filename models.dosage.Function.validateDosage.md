# Function: validateDosage()

> **validateDosage**(`data`): `object`

Defined in: [models/dosage.ts:84](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/models/dosage.ts#L84)

Parses and validates unknown input as a [Dosage](../wiki/models.dosage.TypeAlias.Dosage).

## Parameters

### data

`unknown`

Raw dosage object from storage.

## Returns

A validated [Dosage](../wiki/models.dosage.TypeAlias.Dosage).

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
