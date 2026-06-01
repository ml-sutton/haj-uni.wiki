# Function: findActiveUntakenDose()

> **findActiveUntakenDose**(`dosages`, `now?`): \{ `dosage`: \{ `amount`: `number`; `doses`: `object`[]; `frequencyDays`: `number`; `id`: `string`; `notes`: `string` \| `null`; `timesOfDay`: `object`[]; `unit`: `"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"`; \}; `dose`: \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}; \} \| `null`

Defined in: [utils/doseQueries.ts:73](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/utils/doseQueries.ts#L73)

Finds the earliest-scheduled untaken dose that is currently in the active window.

## Parameters

### dosages

`object`[]

Dosages to scan (often from [flattenDosagesFromMedications](../wiki/utils.doseQueries.Function.flattenDosagesFromMedications)).

### now?

`Date` = `...`

Reference instant (defaults to current time).

## Returns

\{ `dosage`: \{ `amount`: `number`; `doses`: `object`[]; `frequencyDays`: `number`; `id`: `string`; `notes`: `string` \| `null`; `timesOfDay`: `object`[]; `unit`: `"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"`; \}; `dose`: \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}; \} \| `null`

The dosage/dose pair with the soonest `scheduledTime` among active candidates, or `null`.
