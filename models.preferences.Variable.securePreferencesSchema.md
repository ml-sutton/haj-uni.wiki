# Variable: securePreferencesSchema

> `const` **securePreferencesSchema**: `ZodObject`\<\{ `dosesPerDosage`: `ZodDefault`\<`ZodNumber`\>; `lastRecoveryVerifiedAt`: `ZodNullable`\<`ZodDate`\>; `selfDestructAfterFailedAttempts`: `ZodNumber`; \}, `"strip"`, `ZodTypeAny`, \{ `dosesPerDosage`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}, \{ `dosesPerDosage?`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}\>

Defined in: [models/preferences.ts:38](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/models/preferences.ts#L38)

Zod schema for preferences stored inside the encrypted user blob.
