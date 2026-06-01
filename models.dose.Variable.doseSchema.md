# Variable: doseSchema

> `const` **doseSchema**: `ZodObject`\<\{ `id`: `ZodString`; `scheduledTime`: `ZodDate`; `takenTime`: `ZodNullable`\<`ZodDate`\>; \}, `"strip"`, `ZodTypeAny`, \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}, \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}\>

Defined in: [models/dose.ts:10](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/models/dose.ts#L10)

Zod schema for a single scheduled dose instance under a dosage.
