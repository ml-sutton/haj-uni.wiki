# Function: getDepletedMedications()

> **getDepletedMedications**(`medications`): `object`[]

Defined in: [utils/medicationSupply.ts:19](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/utils/medicationSupply.ts#L19)

Filters medications whose supply is depleted.

## Parameters

### medications

`object`[]

Full medication list from the user profile.

## Returns

`object`[]

Subset where [isMedicationSupplyDepleted](../wiki/utils.medicationSupply.Function.isMedicationSupplyDepleted) is true.
