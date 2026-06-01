# Function: readEncryptedDBObject()

> **readEncryptedDBObject**(`key`): `Promise`\<\{ `medications`: `object`[]; `notes`: `object`[]; `preferences`: \{ `dosesPerDosage`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}; `pronouns`: `string`[]; `username`: `string`; \}\>

Defined in: [database/database.ts:453](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/database/database.ts#L453)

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
