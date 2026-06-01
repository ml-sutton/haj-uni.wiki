# Function: extractFrequencyDaysFromLabel()

> **extractFrequencyDaysFromLabel**(`text`): `number` \| `null`

Defined in: [utils/prescriptionLabelParser.ts:93](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/utils/prescriptionLabelParser.ts#L93)

Infers days between doses from common instruction phrases.

## Parameters

### text

`string`

Full OCR text (case-insensitive matching).

## Returns

`number` \| `null`

Interval in days, or `null` if unclear.
