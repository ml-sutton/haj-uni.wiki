# Function: getDoseActiveWindow()

> **getDoseActiveWindow**(`scheduledTime`): `object`

Defined in: [utils/doseQueries.ts:17](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/utils/doseQueries.ts#L17)

Computes the inclusive time window during which an untaken dose is considered active.

## Parameters

### scheduledTime

`Date`

When the dose is due.

## Returns

`object`

`startMs` and `endMs` as Unix epoch milliseconds for use with `Date.getTime()`.

### endMs

> **endMs**: `number`

### startMs

> **startMs**: `number`
