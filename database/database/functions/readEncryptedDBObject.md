# Function: readEncryptedDBObject()

> **readEncryptedDBObject**(`key`): `Promise`\<\{ `medications`: `object`[]; `notes`: `object`[]; `preferences`: \{ `dosesPerDosage`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}; `pronouns`: `string`[]; `username`: `string`; \}\>

Defined in: [database/database.ts:453](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/database/database.ts#L453)

Reads and decrypts the encrypted user profile.

## Parameters

### key

`string`

64-char hex encryption key (master or legacy derived).

## Returns

`Promise`\<\{ `medications`: `object`[]; `notes`: `object`[]; `preferences`: \{ `dosesPerDosage`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}; `pronouns`: `string`[]; `username`: `string`; \}\>

Validated [User](../../../models/user/type-aliases/User.md).

## Throws

When blob is missing, format is invalid, or decryption fails.

## Remarks

If stored data starts with `{`, treats it as legacy unencrypted JSON and validates directly.
