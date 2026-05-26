# Function: generateId()

> **generateId**(): `string`

Defined in: [utils/id.ts:9](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/utils/id.ts#L9)

Generates a short unique id suitable for doses, dosages, notes, and medications.

## Returns

`string`

A string combining a base-36 timestamp and random suffix (e.g. `"m3k2ab-x7f2p9q"`).

## Remarks

Not cryptographically secure; intended for client-side entity keys only.
