# Function: normalizeOcrUnit()

> **normalizeOcrUnit**(`token`): `"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"` \| `null`

Defined in: [utils/prescriptionLabelParser.ts:65](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/utils/prescriptionLabelParser.ts#L65)

Maps OCR unit tokens to app [Unit](../wiki/models.dosage.TypeAlias.Unit) values.

## Parameters

### token

`string`

Raw unit substring from the label.

## Returns

`"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"` \| `null`

Normalized unit, or `null` if unrecognized.
