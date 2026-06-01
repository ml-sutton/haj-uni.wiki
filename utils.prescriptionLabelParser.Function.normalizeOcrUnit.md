# Function: normalizeOcrUnit()

> **normalizeOcrUnit**(`token`): `"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"` \| `null`

Defined in: [utils/prescriptionLabelParser.ts:65](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/utils/prescriptionLabelParser.ts#L65)

Maps OCR unit tokens to app [Unit](../wiki/models.dosage.TypeAlias.Unit) values.

## Parameters

### token

`string`

Raw unit substring from the label.

## Returns

`"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"` \| `null`

Normalized unit, or `null` if unrecognized.
