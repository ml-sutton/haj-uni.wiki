# Function: validateMedication()

> **validateMedication**(`data`): `object`

Defined in: [models/medication.ts:41](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/models/medication.ts#L41)

Parses and validates unknown input as a [Medication](../type-aliases/Medication.md).

## Parameters

### data

`unknown`

Raw medication object from storage or API.

## Returns

`object`

A validated [Medication](../type-aliases/Medication.md).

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

When the shape does not match [medicationSchema](../variables/medicationSchema.md).
