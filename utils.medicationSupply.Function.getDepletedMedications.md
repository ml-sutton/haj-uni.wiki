# Function: getDepletedMedications()

> **getDepletedMedications**(`medications`): `object`[]

Defined in: [utils/medicationSupply.ts:19](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/utils/medicationSupply.ts#L19)

Filters medications whose supply is depleted.

## Parameters

### medications

`object`[]

Full medication list from the user profile.

## Returns

`object`[]

Subset where [isMedicationSupplyDepleted](../wiki/utils.medicationSupply.Function.isMedicationSupplyDepleted) is true.
