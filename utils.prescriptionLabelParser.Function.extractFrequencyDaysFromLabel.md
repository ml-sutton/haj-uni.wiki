# Function: extractFrequencyDaysFromLabel()

> **extractFrequencyDaysFromLabel**(`text`): `number` \| `null`

Defined in: [utils/prescriptionLabelParser.ts:93](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/utils/prescriptionLabelParser.ts#L93)

Infers days between doses from common instruction phrases.

## Parameters

### text

`string`

Full OCR text (case-insensitive matching).

## Returns

`number` \| `null`

Interval in days, or `null` if unclear.
