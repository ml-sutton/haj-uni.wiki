# Function: recoverAccountWithMnemonic()

> **recoverAccountWithMnemonic**(`mnemonicNormalized`, `newPin`): `Promise`\<\{ `masterKey`: `string`; `user`: \{ `medications`: `object`[]; `notes`: `object`[]; `preferences`: \{ `dosesPerDosage`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}; `pronouns`: `string`[]; `username`: `string`; \}; \}\>

Defined in: [database/database.ts:164](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/database/database.ts#L164)

Recovers access with a mnemonic, sets a new PIN wrap, and rotates the PIN salt.

## Parameters

### mnemonicNormalized

`string`

Valid recovery phrase (normalized).

### newPin

`string`

New PIN to use going forward.

## Returns

`Promise`\<\{ `masterKey`: `string`; `user`: \{ `medications`: `object`[]; `notes`: `object`[]; `preferences`: \{ `dosesPerDosage`: `number`; `lastRecoveryVerifiedAt`: `Date` \| `null`; `selfDestructAfterFailedAttempts`: `number`; \}; `pronouns`: `string`[]; `username`: `string`; \}; \}\>

Session `masterKey` and decrypted [User](../wiki/models.user.TypeAlias.User) (also re-written encrypted).

## Throws

When recovery is not configured, phrase is wrong, or decryption fails.

## Remarks

Master key material is unchanged; only PIN-derived wrap and salt are rotated.
