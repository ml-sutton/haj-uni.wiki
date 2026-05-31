# Function: findActiveUntakenDose()

> **findActiveUntakenDose**(`dosages`, `now?`): \{ `dosage`: \{ `amount`: `number`; `doses`: `object`[]; `frequencyDays`: `number`; `id`: `string`; `notes`: `string` \| `null`; `timesOfDay`: `object`[]; `unit`: `"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"`; \}; `dose`: \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}; \} \| `null`

Defined in: [utils/doseQueries.ts:73](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/utils/doseQueries.ts#L73)

Finds the earliest-scheduled untaken dose that is currently in the active window.

## Parameters

### dosages

`object`[]

Dosages to scan (often from [flattenDosagesFromMedications](flattenDosagesFromMedications.md)).

### now?

`Date` = `...`

Reference instant (defaults to current time).

## Returns

\{ `dosage`: \{ `amount`: `number`; `doses`: `object`[]; `frequencyDays`: `number`; `id`: `string`; `notes`: `string` \| `null`; `timesOfDay`: `object`[]; `unit`: `"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"`; \}; `dose`: \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}; \} \| `null`

The dosage/dose pair with the soonest `scheduledTime` among active candidates, or `null`.
