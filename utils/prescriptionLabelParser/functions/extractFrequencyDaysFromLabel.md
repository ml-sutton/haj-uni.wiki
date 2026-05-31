# Function: extractFrequencyDaysFromLabel()

> **extractFrequencyDaysFromLabel**(`text`): `number` \| `null`

Defined in: [utils/prescriptionLabelParser.ts:93](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/utils/prescriptionLabelParser.ts#L93)

Infers days between doses from common instruction phrases.

## Parameters

### text

`string`

Full OCR text (case-insensitive matching).

## Returns

`number` \| `null`

Interval in days, or `null` if unclear.
