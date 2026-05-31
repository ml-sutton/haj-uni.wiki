# Function: flattenDosagesFromMedications()

> **flattenDosagesFromMedications**(`medications`): `object`[]

Defined in: [utils/doseQueries.ts:42](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/utils/doseQueries.ts#L42)

Flattens all dosages from a list of medications into a single array.

## Parameters

### medications

`object`[]

User's medications from the encrypted profile.

## Returns

Every [Dosage](../../../models/dosage/type-aliases/Dosage.md) across all medications, in medication order.
