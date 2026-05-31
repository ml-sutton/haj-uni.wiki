# Function: flattenDosagesFromMedications()

> **flattenDosagesFromMedications**(`medications`): `object`[]

Defined in: [utils/doseQueries.ts:42](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/utils/doseQueries.ts#L42)

Flattens all dosages from a list of medications into a single array.

## Parameters

### medications

`object`[]

User's medications from the encrypted profile.

## Returns

Every [Dosage](../../../models/dosage/type-aliases/Dosage.md) across all medications, in medication order.
