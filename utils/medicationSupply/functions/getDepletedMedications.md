# Function: getDepletedMedications()

> **getDepletedMedications**(`medications`): `object`[]

Defined in: [utils/medicationSupply.ts:19](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/utils/medicationSupply.ts#L19)

Filters medications whose supply is depleted.

## Parameters

### medications

`object`[]

Full medication list from the user profile.

## Returns

`object`[]

Subset where [isMedicationSupplyDepleted](isMedicationSupplyDepleted.md) is true.
