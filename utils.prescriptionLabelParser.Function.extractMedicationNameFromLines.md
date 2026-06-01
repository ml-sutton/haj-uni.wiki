# Function: extractMedicationNameFromLines()

> **extractMedicationNameFromLines**(`lines`): `string` \| `null`

Defined in: [utils/prescriptionLabelParser.ts:112](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/utils/prescriptionLabelParser.ts#L112)

Picks a medication name line from OCR blocks (first substantive non-instruction line).

## Parameters

### lines

`string`[]

Non-empty trimmed lines from the label.

## Returns

`string` \| `null`

Best-guess drug name, or `null`.
