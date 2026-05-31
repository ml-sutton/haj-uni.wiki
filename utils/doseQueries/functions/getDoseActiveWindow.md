# Function: getDoseActiveWindow()

> **getDoseActiveWindow**(`scheduledTime`): `object`

Defined in: [utils/doseQueries.ts:17](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/utils/doseQueries.ts#L17)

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
