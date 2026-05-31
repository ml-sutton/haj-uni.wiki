# Function: login()

> **login**(`pin`): `Promise`\<`string`\>

Defined in: [database/database.ts:206](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/database/database.ts#L206)

Verifies the PIN and returns the master (or legacy derived) encryption key for the session.

## Parameters

### pin

`string`

User PIN attempt.

## Returns

`Promise`\<`string`\>

64-char hex key used with [readEncryptedDBObject](readEncryptedDBObject.md) / [writeEncryptedDBObject](writeEncryptedDBObject.md).

## Throws

`"No PIN registered"` when salt is missing.

## Throws

`"Invalid PIN"` when unwrap or decryption fails.

## Remarks

Supports legacy accounts where the derived PIN key directly encrypts the database (no master wrap).
