# Function: extractDosageFromLabel()

> **extractDosageFromLabel**(`text`): `object`

Defined in: [utils/prescriptionLabelParser.ts:77](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/utils/prescriptionLabelParser.ts#L77)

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
