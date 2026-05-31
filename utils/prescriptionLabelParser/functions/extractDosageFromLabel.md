# Function: extractDosageFromLabel()

> **extractDosageFromLabel**(`text`): `object`

Defined in: [utils/prescriptionLabelParser.ts:77](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/utils/prescriptionLabelParser.ts#L77)

Finds the first dosage strength on the label (e.g. `2 mg`, `100 mcg`).

## Parameters

### text

`string`

Full OCR text.

## Returns

`object`

Amount and unit, or nulls when no match.

### amount

> **amount**: `number` \| `null`

### unit

> **unit**: `"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"` \| `null`
