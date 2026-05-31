# Function: parsePrescriptionLabel()

> **parsePrescriptionLabel**(`rawText`): [`ParsedPrescriptionLabel`](../type-aliases/ParsedPrescriptionLabel.md)

Defined in: [utils/prescriptionLabelParser.ts:138](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/utils/prescriptionLabelParser.ts#L138)

Parses raw on-device OCR text into form-friendly prescription fields.

## Parameters

### rawText

`string`

Full text from recognizeText or similar.

## Returns

[`ParsedPrescriptionLabel`](../type-aliases/ParsedPrescriptionLabel.md)

Parsed name, dosage, frequency, and original text.

## Remarks

Heuristic only; user should verify before saving.
