# Function: extractDosageFromLabel()

> **extractDosageFromLabel**(`text`): `object`

Defined in: [utils/prescriptionLabelParser.ts:77](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/utils/prescriptionLabelParser.ts#L77)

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
