# Function: getDepletedMedications()

> **getDepletedMedications**(`medications`): `object`[]

Defined in: [utils/medicationSupply.ts:19](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/utils/medicationSupply.ts#L19)

Filters medications whose supply is depleted.

## Parameters

### medications

`object`[]

Full medication list from the user profile.

## Returns

`object`[]

Subset where [isMedicationSupplyDepleted](isMedicationSupplyDepleted.md) is true.
