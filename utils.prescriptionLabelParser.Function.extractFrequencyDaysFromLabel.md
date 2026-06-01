# Function: extractFrequencyDaysFromLabel()

> **extractFrequencyDaysFromLabel**(`text`): `number` \| `null`

Defined in: [utils/prescriptionLabelParser.ts:93](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/utils/prescriptionLabelParser.ts#L93)

Infers days between doses from common instruction phrases.

## Parameters

### text

`string`

Full OCR text (case-insensitive matching).

## Returns

`number` \| `null`

Interval in days, or `null` if unclear.
