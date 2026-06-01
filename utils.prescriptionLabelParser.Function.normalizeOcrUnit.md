# Function: normalizeOcrUnit()

> **normalizeOcrUnit**(`token`): `"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"` \| `null`

Defined in: [utils/prescriptionLabelParser.ts:65](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/utils/prescriptionLabelParser.ts#L65)

Maps OCR unit tokens to app [Unit](../wiki/models.dosage.TypeAlias.Unit) values.

## Parameters

### token

`string`

Raw unit substring from the label.

## Returns

`"Other"` \| `"mg"` \| `"mL"` \| `"mcg"` \| `"g"` \| `"IU"` \| `"patch"` \| `null`

Normalized unit, or `null` if unrecognized.
