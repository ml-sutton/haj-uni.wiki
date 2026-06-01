# Function: isUntakenDoseInActiveWindow()

> **isUntakenDoseInActiveWindow**(`dose`, `now?`): `boolean`

Defined in: [utils/doseQueries.ts:29](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/utils/doseQueries.ts#L29)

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
