# Function: readEncryptedDBObject()

> **readEncryptedDBObject**(`key`): `Promise`\<\{ `medications`: `object`[]; `notes`: `object`[]; `preferences`: \{ `dosesPerDosage`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}; `pronouns`: `string`[]; `username`: `string`; \}\>

Defined in: [database/database.ts:453](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/database/database.ts#L453)

Reads and decrypts the encrypted user profile.

## Parameters

### key

`string`

64-char hex encryption key (master or legacy derived).

## Returns

`Promise`\<\{ `medications`: `object`[]; `notes`: `object`[]; `preferences`: \{ `dosesPerDosage`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}; `pronouns`: `string`[]; `username`: `string`; \}\>

Validated [User](../wiki/models.user.TypeAlias.User).

## Throws

When blob is missing, format is invalid, or decryption fails.

## Remarks

If stored data starts with `{`, treats it as legacy unencrypted JSON and validates directly.
