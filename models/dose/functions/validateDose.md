# Function: validateDose()

> **validateDose**(`data`): `object`

Defined in: [models/dose.ts:26](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/models/dose.ts#L26)

Parses and validates unknown input as a [Dose](../type-aliases/Dose.md).

## Parameters

### data

`unknown`

Raw dose object from storage.

## Returns

`object`

A validated [Dose](../type-aliases/Dose.md).

### id

> **id**: `string`

### scheduledTime

> **scheduledTime**: `Date`

### takenTime

> **takenTime**: `Date` \| `null`

## Throws

When validation fails.
