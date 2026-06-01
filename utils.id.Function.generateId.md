# Function: generateId()

> **generateId**(): `string`

Defined in: [utils/id.ts:9](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/utils/id.ts#L9)

Generates a short unique id suitable for doses, dosages, notes, and medications.

## Returns

`string`

A string combining a base-36 timestamp and random suffix (e.g. `"m3k2ab-x7f2p9q"`).

## Remarks

Not cryptographically secure; intended for client-side entity keys only.
