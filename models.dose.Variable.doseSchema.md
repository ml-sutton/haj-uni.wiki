# Variable: doseSchema

> `const` **doseSchema**: `ZodObject`\<\{ `id`: `ZodString`; `scheduledTime`: `ZodDate`; `takenTime`: `ZodNullable`\<`ZodDate`\>; \}, `"strip"`, `ZodTypeAny`, \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}, \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}\>

Defined in: [models/dose.ts:10](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/models/dose.ts#L10)

Zod schema for a single scheduled dose instance under a dosage.
