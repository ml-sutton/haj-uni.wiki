# Function: applyParsedPrescriptionToForm()

> **applyParsedPrescriptionToForm**(`parsed`, `apply`): `object`

Defined in: [service/prescriptionOcrService.ts:122](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/prescriptionOcrService.ts#L122)

Applies parsed OCR fields to dose-create form setters.

## Parameters

### parsed

[`ParsedPrescriptionLabel`](../../../utils/prescriptionLabelParser/type-aliases/ParsedPrescriptionLabel.md)

Output from [scanPrescriptionLabel](scanPrescriptionLabel.md).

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
