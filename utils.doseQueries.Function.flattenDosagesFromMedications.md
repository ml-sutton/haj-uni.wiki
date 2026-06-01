# Function: flattenDosagesFromMedications()

> **flattenDosagesFromMedications**(`medications`): `object`[]

Defined in: [utils/doseQueries.ts:42](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/utils/doseQueries.ts#L42)

Flattens all dosages from a list of medications into a single array.

## Parameters

### medications

`object`[]

User's medications from the encrypted profile.

## Returns

Every [Dosage](../wiki/models.dosage.TypeAlias.Dosage) across all medications, in medication order.
