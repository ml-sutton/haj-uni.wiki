# Function: scanPrescriptionLabel()

> **scanPrescriptionLabel**(): `Promise`\<[`ParsedPrescriptionLabel`](../../../utils/prescriptionLabelParser/type-aliases/ParsedPrescriptionLabel.md)\>

Defined in: [service/prescriptionOcrService.ts:54](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/prescriptionOcrService.ts#L54)

Captures a prescription label photo and runs on-device OCR (ML Kit / Vision).

## Returns

`Promise`\<[`ParsedPrescriptionLabel`](../../../utils/prescriptionLabelParser/type-aliases/ParsedPrescriptionLabel.md)\>

Parsed label fields for the dose create form.

## Throws

When the platform, permissions, capture, or OCR fails.

## Remarks

Requires a development build or EAS build; not supported in Expo Go or web.
