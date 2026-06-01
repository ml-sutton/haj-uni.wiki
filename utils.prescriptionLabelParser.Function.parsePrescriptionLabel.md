# Function: parsePrescriptionLabel()

> **parsePrescriptionLabel**(`rawText`): [`ParsedPrescriptionLabel`](../wiki/utils.prescriptionLabelParser.TypeAlias.ParsedPrescriptionLabel)

Defined in: [utils/prescriptionLabelParser.ts:138](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/utils/prescriptionLabelParser.ts#L138)

Parses raw on-device OCR text into form-friendly prescription fields.

## Parameters

### rawText

`string`

Full text from recognizeText or similar.

## Returns

[`ParsedPrescriptionLabel`](../wiki/utils.prescriptionLabelParser.TypeAlias.ParsedPrescriptionLabel)

Parsed name, dosage, frequency, and original text.

## Remarks

Heuristic only; user should verify before saving.
