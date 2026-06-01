# Variable: unitSchema

> `const` **unitSchema**: `ZodEnum`\<\[`"mg"`, `"mL"`, `"mcg"`, `"g"`, `"IU"`, `"patch"`, `"Other"`\]\>

Defined in: [models/dosage.ts:10](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/models/dosage.ts#L10)

Unit of measure for a dosage amount (e.g. mg, patch, IU).

## Remarks

`"Other"` is used when the prescriber's unit does not match a built-in option.
