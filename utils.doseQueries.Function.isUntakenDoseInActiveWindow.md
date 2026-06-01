# Function: isUntakenDoseInActiveWindow()

> **isUntakenDoseInActiveWindow**(`dose`, `now?`): `boolean`

Defined in: [utils/doseQueries.ts:29](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/utils/doseQueries.ts#L29)

Whether an untaken dose is inside its active window relative to `now`.

## Parameters

### dose

Dose to evaluate; taken doses always return `false`.

#### id

`string` = `...`

#### scheduledTime

`Date` = `...`

#### takenTime

`Date` \| `null` = `...`

### now?

`Date` = `...`

Reference instant (defaults to current time).

## Returns

`boolean`

`true` from 5 minutes before scheduled time through 10 minutes after.
