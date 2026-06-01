# Variable: doseSchema

> `const` **doseSchema**: `ZodObject`\<\{ `id`: `ZodString`; `scheduledTime`: `ZodDate`; `takenTime`: `ZodNullable`\<`ZodDate`\>; \}, `"strip"`, `ZodTypeAny`, \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}, \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}\>

Defined in: [models/dose.ts:10](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/models/dose.ts#L10)

Zod schema for a single scheduled dose instance under a dosage.
