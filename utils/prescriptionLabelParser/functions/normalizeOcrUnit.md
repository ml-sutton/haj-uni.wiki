# Function: normalizeOcrUnit()

> **normalizeOcrUnit**(`token`): `"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"` \| `null`

Defined in: [utils/prescriptionLabelParser.ts:65](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/utils/prescriptionLabelParser.ts#L65)

Maps OCR unit tokens to app [Unit](../../../models/dosage/type-aliases/Unit.md) values.

## Parameters

### token

`string`

Raw unit substring from the label.

## Returns

`"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"` \| `null`

Normalized unit, or `null` if unrecognized.
