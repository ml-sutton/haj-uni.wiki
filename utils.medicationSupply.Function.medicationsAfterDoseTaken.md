# Function: medicationsAfterDoseTaken()

> **medicationsAfterDoseTaken**(`medications`, `medicationId`, `dosageId`, `doseId`): `object`[]

Defined in: [utils/medicationSupply.ts:35](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/utils/medicationSupply.ts#L35)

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
