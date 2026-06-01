# Function: validateMedication()

> **validateMedication**(`data`): `object`

Defined in: [models/medication.ts:41](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/models/medication.ts#L41)

Parses and validates unknown input as a [Medication](../wiki/models.medication.TypeAlias.Medication).

## Parameters

### data

`unknown`

Raw medication object from storage or API.

## Returns

`object`

A validated [Medication](../wiki/models.medication.TypeAlias.Medication).

### dosages

> **dosages**: `object`[]

### id

> **id**: `string`

### ingestionMethod

> **ingestionMethod**: `"Oral"` \| `"Gel"` \| `"Patch"` \| `"Subcutaneous injection"` \| `"Intramuscular injection"` \| `"Other"` = `ingestionMethodSchema`

### medicationType

> **medicationType**: `"Hormone"` \| `"Blocker"` \| `"Helper"` = `medicationTypeSchema`

### name

> **name**: `string`

### quantity

> **quantity**: `number`

### refillAlertOn

> **refillAlertOn**: `boolean`

### refillAlertQty

> **refillAlertQty**: `number`

## Throws

When the shape does not match [medicationSchema](../wiki/models.medication.Variable.medicationSchema).
