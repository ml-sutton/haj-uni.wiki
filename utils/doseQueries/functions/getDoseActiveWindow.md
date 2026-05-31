# Function: getDoseActiveWindow()

> **getDoseActiveWindow**(`scheduledTime`): `object`

Defined in: [utils/doseQueries.ts:17](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/utils/doseQueries.ts#L17)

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
