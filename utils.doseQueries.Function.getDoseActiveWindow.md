# Function: getDoseActiveWindow()

> **getDoseActiveWindow**(`scheduledTime`): `object`

Defined in: [utils/doseQueries.ts:17](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/utils/doseQueries.ts#L17)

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
