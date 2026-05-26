# Variable: securePreferencesSchema

> `const` **securePreferencesSchema**: `ZodObject`\<\{ `dosesPerDosage`: `ZodDefault`\<`ZodNumber`\>; `lastRecoveryVerifiedAt`: `ZodNullable`\<`ZodDate`\>; `selfDestructAfterFailedAttempts`: `ZodNumber`; \}, `"strip"`, `ZodTypeAny`, \{ `dosesPerDosage`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}, \{ `dosesPerDosage?`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}\>

Defined in: [models/preferences.ts:38](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/models/preferences.ts#L38)

Zod schema for preferences stored inside the encrypted user blob.
