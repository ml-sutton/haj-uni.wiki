# Function: extractFrequencyDaysFromLabel()

> **extractFrequencyDaysFromLabel**(`text`): `number` \| `null`

Defined in: [utils/prescriptionLabelParser.ts:93](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/utils/prescriptionLabelParser.ts#L93)

Infers days between doses from common instruction phrases.

## Parameters

### text

`string`

Full OCR text (case-insensitive matching).

## Returns

`number` \| `null`

Interval in days, or `null` if unclear.
