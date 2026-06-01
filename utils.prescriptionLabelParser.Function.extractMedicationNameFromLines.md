# Function: extractMedicationNameFromLines()

> **extractMedicationNameFromLines**(`lines`): `string` \| `null`

Defined in: [utils/prescriptionLabelParser.ts:112](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/utils/prescriptionLabelParser.ts#L112)

Picks a medication name line from OCR blocks (first substantive non-instruction line).

## Parameters

### lines

`string`[]

Non-empty trimmed lines from the label.

## Returns

`string` \| `null`

Best-guess drug name, or `null`.
