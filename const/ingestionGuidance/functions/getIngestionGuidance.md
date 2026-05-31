# Function: getIngestionGuidance()

> **getIngestionGuidance**(`method`): `object`

Defined in: [const/ingestionGuidance.ts:12](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/const/ingestionGuidance.ts#L12)

Returns general ingestion reminders for a given administration method.

## Parameters

### method

`"Oral"` \| `"Gel"` \| `"Patch"` \| `"Subcutaneous injection"` \| `"Intramuscular injection"` \| `"Other"`

[IngestionMethod](../../../models/dosage/type-aliases/IngestionMethod.md) from the user's medication record.

## Returns

`object`

Object with `headline` (short title) and `steps` (ordered reminders; not medical advice).

### headline

> **headline**: `string`

### steps

> **steps**: `string`[]

## Remarks

Content is educational only — not medical advice. Users should follow their clinician and pharmacy label.
