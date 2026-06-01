# Function: login()

> **login**(`pin`): `Promise`\<`string`\>

Defined in: [database/database.ts:206](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/database/database.ts#L206)

Verifies the PIN and returns the master (or legacy derived) encryption key for the session.

## Parameters

### pin

`string`

User PIN attempt.

## Returns

`Promise`\<`string`\>

64-char hex key used with [readEncryptedDBObject](../wiki/database.database.Function.readEncryptedDBObject) / [writeEncryptedDBObject](../wiki/database.database.Function.writeEncryptedDBObject).

## Throws

`"No PIN registered"` when salt is missing.

## Throws

`"Invalid PIN"` when unwrap or decryption fails.

## Remarks

Supports legacy accounts where the derived PIN key directly encrypts the database (no master wrap).
