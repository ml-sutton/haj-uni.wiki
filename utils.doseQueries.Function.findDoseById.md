# Function: findDoseById()

> **findDoseById**(`medications`, `doseId`): \{ `dosage`: \{ `amount`: `number`; `doses`: `object`[]; `frequencyDays`: `number`; `id`: `string`; `notes`: `string` \| `null`; `timesOfDay`: `object`[]; `unit`: `"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"`; \}; `dose`: \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}; `medication`: \{ `dosages`: `object`[]; `id`: `string`; `ingestionMethod`: `"Oral"` \| `"Gel"` \| `"Patch"` \| `"Subcutaneous injection"` \| `"Intramuscular injection"` \| `"Other"`; `medicationType`: `"Hormone"` \| `"Blocker"` \| `"Helper"`; `name`: `string`; `quantity`: `number`; `refillAlertOn`: `boolean`; `refillAlertQty`: `number`; \}; \} \| `null`

Defined in: [utils/doseQueries.ts:53](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/utils/doseQueries.ts#L53)

Locates a dose by ID across all medications and dosages.

## Parameters

### medications

`object`[]

Full medication list to search.

### doseId

`string`

Target dose identifier.

## Returns

\{ `dosage`: \{ `amount`: `number`; `doses`: `object`[]; `frequencyDays`: `number`; `id`: `string`; `notes`: `string` \| `null`; `timesOfDay`: `object`[]; `unit`: `"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"`; \}; `dose`: \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}; `medication`: \{ `dosages`: `object`[]; `id`: `string`; `ingestionMethod`: `"Oral"` \| `"Gel"` \| `"Patch"` \| `"Subcutaneous injection"` \| `"Intramuscular injection"` \| `"Other"`; `medicationType`: `"Hormone"` \| `"Blocker"` \| `"Helper"`; `name`: `string`; `quantity`: `number`; `refillAlertOn`: `boolean`; `refillAlertQty`: `number`; \}; \} \| `null`

Parent medication, dosage, and dose, or `null` if not found.
