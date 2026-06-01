# Function: extractMedicationNameFromLines()

> **extractMedicationNameFromLines**(`lines`): `string` \| `null`

Defined in: [utils/prescriptionLabelParser.ts:112](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/utils/prescriptionLabelParser.ts#L112)

Picks a medication name line from OCR blocks (first substantive non-instruction line).

## Parameters

### lines

`string`[]

Non-empty trimmed lines from the label.

## Returns

`string` \| `null`

Best-guess drug name, or `null`.
