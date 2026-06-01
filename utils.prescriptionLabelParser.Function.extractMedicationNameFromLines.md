# Function: extractMedicationNameFromLines()

> **extractMedicationNameFromLines**(`lines`): `string` \| `null`

Defined in: [utils/prescriptionLabelParser.ts:112](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/utils/prescriptionLabelParser.ts#L112)

Picks a medication name line from OCR blocks (first substantive non-instruction line).

## Parameters

### lines

`string`[]

Non-empty trimmed lines from the label.

## Returns

`string` \| `null`

Best-guess drug name, or `null`.
