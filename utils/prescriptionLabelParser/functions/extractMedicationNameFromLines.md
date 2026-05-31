# Function: extractMedicationNameFromLines()

> **extractMedicationNameFromLines**(`lines`): `string` \| `null`

Defined in: [utils/prescriptionLabelParser.ts:112](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/utils/prescriptionLabelParser.ts#L112)

Picks a medication name line from OCR blocks (first substantive non-instruction line).

## Parameters

### lines

`string`[]

Non-empty trimmed lines from the label.

## Returns

`string` \| `null`

Best-guess drug name, or `null`.
