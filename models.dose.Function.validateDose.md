# Function: validateDose()

> **validateDose**(`data`): `object`

Defined in: [models/dose.ts:26](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/models/dose.ts#L26)

Parses and validates unknown input as a [Dose](../wiki/models.dose.TypeAlias.Dose).

## Parameters

### data

`unknown`

Raw dose object from storage.

## Returns

`object`

A validated [Dose](../wiki/models.dose.TypeAlias.Dose).

### id

> **id**: `string`

### scheduledTime

> **scheduledTime**: `Date`

### takenTime

> **takenTime**: `Date` \| `null`

## Throws

When validation fails.
