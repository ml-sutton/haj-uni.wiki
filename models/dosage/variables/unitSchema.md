# Variable: unitSchema

> `const` **unitSchema**: `ZodEnum`\<\[`"mg"`, `"mL"`, `"mcg"`, `"g"`, `"IU"`, `"patch"`, `"Other"`\]\>

Defined in: [models/dosage.ts:10](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/models/dosage.ts#L10)

Unit of measure for a dosage amount (e.g. mg, patch, IU).

## Remarks

`"Other"` is used when the prescriber's unit does not match a built-in option.
