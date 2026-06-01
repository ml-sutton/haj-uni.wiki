# Function: flattenDosagesFromMedications()

> **flattenDosagesFromMedications**(`medications`): `object`[]

Defined in: [utils/doseQueries.ts:42](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/utils/doseQueries.ts#L42)

Flattens all dosages from a list of medications into a single array.

## Parameters

### medications

`object`[]

User's medications from the encrypted profile.

## Returns

Every [Dosage](../wiki/models.dosage.TypeAlias.Dosage) across all medications, in medication order.
