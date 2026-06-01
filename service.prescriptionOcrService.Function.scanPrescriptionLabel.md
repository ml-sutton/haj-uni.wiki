# Function: scanPrescriptionLabel()

> **scanPrescriptionLabel**(): `Promise`\<[`ParsedPrescriptionLabel`](../wiki/utils.prescriptionLabelParser.TypeAlias.ParsedPrescriptionLabel)\>

Defined in: [service/prescriptionOcrService.ts:54](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/prescriptionOcrService.ts#L54)

Captures a prescription label photo and runs on-device OCR (ML Kit / Vision).

## Returns

`Promise`\<[`ParsedPrescriptionLabel`](../wiki/utils.prescriptionLabelParser.TypeAlias.ParsedPrescriptionLabel)\>

Parsed label fields for the dose create form.

## Throws

When the platform, permissions, capture, or OCR fails.

## Remarks

Requires a development build or EAS build; not supported in Expo Go or web.
