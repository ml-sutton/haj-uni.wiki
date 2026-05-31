# Variable: doseSchema

> `const` **doseSchema**: `ZodObject`\<\{ `id`: `ZodString`; `scheduledTime`: `ZodDate`; `takenTime`: `ZodNullable`\<`ZodDate`\>; \}, `"strip"`, `ZodTypeAny`, \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}, \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}\>

Defined in: [models/dose.ts:10](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/models/dose.ts#L10)

Zod schema for a single scheduled dose instance under a dosage.
