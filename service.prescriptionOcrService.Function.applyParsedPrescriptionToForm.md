# Function: applyParsedPrescriptionToForm()

> **applyParsedPrescriptionToForm**(`parsed`, `apply`): `object`

Defined in: [service/prescriptionOcrService.ts:122](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/prescriptionOcrService.ts#L122)

Applies parsed OCR fields to dose-create form setters.

## Parameters

### parsed

[`ParsedPrescriptionLabel`](../wiki/utils.prescriptionLabelParser.TypeAlias.ParsedPrescriptionLabel)

Output from [scanPrescriptionLabel](../wiki/service.prescriptionOcrService.Function.scanPrescriptionLabel).

### apply

Callbacks that update React state on the create screen.

#### createNewMedicationId

`string`

#### setDosageAmount

(`v`) => `void`

#### setFrequencyDays

(`v`) => `void`

#### setName

(`v`) => `void`

#### setSelectedMedicationId

(`v`) => `void`

#### setUnit

(`v`) => `void`

## Returns

`object`

### fieldsApplied

> **fieldsApplied**: `string`[]
