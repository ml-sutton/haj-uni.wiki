# Variable: unitSchema

> `const` **unitSchema**: `ZodEnum`\<\[`"mg"`, `"mL"`, `"mcg"`, `"g"`, `"IU"`, `"patch"`, `"Other"`\]\>

Defined in: [models/dosage.ts:10](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/models/dosage.ts#L10)

Unit of measure for a dosage amount (e.g. mg, patch, IU).

## Remarks

`"Other"` is used when the prescriber's unit does not match a built-in option.
