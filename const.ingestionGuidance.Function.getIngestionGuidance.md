# Function: getIngestionGuidance()

> **getIngestionGuidance**(`method`): `object`

Defined in: [const/ingestionGuidance.ts:12](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/const/ingestionGuidance.ts#L12)

Returns general ingestion reminders for a given administration method.

## Parameters

### method

`"Oral"` \| `"Gel"` \| `"Patch"` \| `"Subcutaneous injection"` \| `"Intramuscular injection"` \| `"Other"`

[IngestionMethod](../wiki/models.dosage.TypeAlias.IngestionMethod) from the user's medication record.

## Returns

`object`

Object with `headline` (short title) and `steps` (ordered reminders; not medical advice).

### headline

> **headline**: `string`

### steps

> **steps**: `string`[]

## Remarks

Content is educational only — not medical advice. Users should follow their clinician and pharmacy label.
