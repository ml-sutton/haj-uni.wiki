# Function: validateDose()

> **validateDose**(`data`): `object`

Defined in: [models/dose.ts:26](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/models/dose.ts#L26)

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
