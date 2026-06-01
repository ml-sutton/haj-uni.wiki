# Variable: securePreferencesSchema

> `const` **securePreferencesSchema**: `ZodObject`\<\{ `dosesPerDosage`: `ZodDefault`\<`ZodNumber`\>; `lastRecoveryVerifiedAt`: `ZodNullable`\<`ZodDate`\>; `selfDestructAfterFailedAttempts`: `ZodNumber`; \}, `"strip"`, `ZodTypeAny`, \{ `dosesPerDosage`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}, \{ `dosesPerDosage?`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}\>

Defined in: [models/preferences.ts:38](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/models/preferences.ts#L38)

Zod schema for preferences stored inside the encrypted user blob.
