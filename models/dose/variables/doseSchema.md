# Variable: doseSchema

> `const` **doseSchema**: `ZodObject`\<\{ `id`: `ZodString`; `scheduledTime`: `ZodDate`; `takenTime`: `ZodNullable`\<`ZodDate`\>; \}, `"strip"`, `ZodTypeAny`, \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}, \{ `id`: `string`; `scheduledTime`: `Date`; `takenTime`: `Date` \| `null`; \}\>

Defined in: [models/dose.ts:10](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/models/dose.ts#L10)

Zod schema for a single scheduled dose instance under a dosage.
