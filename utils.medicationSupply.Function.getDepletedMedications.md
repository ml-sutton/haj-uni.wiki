# Function: getDepletedMedications()

> **getDepletedMedications**(`medications`): `object`[]

Defined in: [utils/medicationSupply.ts:19](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/utils/medicationSupply.ts#L19)

Filters medications whose supply is depleted.

## Parameters

### medications

`object`[]

Full medication list from the user profile.

## Returns

`object`[]

Subset where [isMedicationSupplyDepleted](../wiki/utils.medicationSupply.Function.isMedicationSupplyDepleted) is true.
