# Function: medicationsAfterDoseUntaken()

> **medicationsAfterDoseUntaken**(`medications`, `medicationId`, `dosageId`, `doseId`): `object`[]

Defined in: [utils/medicationSupply.ts:69](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/utils/medicationSupply.ts#L69)

Returns an updated medication list after undoing a taken dose.

## Parameters

### medications

`object`[]

Current medications array (not mutated).

### medicationId

`string`

ID of the medication containing the dose.

### dosageId

`string`

ID of the dosage containing the dose.

### doseId

`string`

ID of the dose to mark untaken.

## Returns

`object`[]

New array: matching dose gets `takenTime: null`, supply increments by 1.
