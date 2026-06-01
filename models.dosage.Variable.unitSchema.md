# Variable: unitSchema

> `const` **unitSchema**: `ZodEnum`\<\[`"mg"`, `"mL"`, `"mcg"`, `"g"`, `"IU"`, `"patch"`, `"Other"`\]\>

Defined in: [models/dosage.ts:10](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/models/dosage.ts#L10)

Unit of measure for a dosage amount (e.g. mg, patch, IU).

## Remarks

`"Other"` is used when the prescriber's unit does not match a built-in option.
