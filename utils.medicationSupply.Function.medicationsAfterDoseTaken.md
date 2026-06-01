# Function: medicationsAfterDoseTaken()

> **medicationsAfterDoseTaken**(`medications`, `medicationId`, `dosageId`, `doseId`): `object`[]

Defined in: [utils/medicationSupply.ts:35](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/utils/medicationSupply.ts#L35)

Returns an updated medication list after marking one dose as taken.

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

ID of the dose to mark taken.

## Returns

`object`[]

New array: matching dose gets `takenTime: now`, supply decrements by 1 (floored at 0).

## Remarks

Other medications and doses are shallow-copied unchanged.
