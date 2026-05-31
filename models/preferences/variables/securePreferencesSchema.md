# Variable: securePreferencesSchema

> `const` **securePreferencesSchema**: `ZodObject`\<\{ `dosesPerDosage`: `ZodDefault`\<`ZodNumber`\>; `lastRecoveryVerifiedAt`: `ZodNullable`\<`ZodDate`\>; `selfDestructAfterFailedAttempts`: `ZodNumber`; \}, `"strip"`, `ZodTypeAny`, \{ `dosesPerDosage`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}, \{ `dosesPerDosage?`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}\>

Defined in: [models/preferences.ts:38](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/models/preferences.ts#L38)

Zod schema for preferences stored inside the encrypted user blob.
