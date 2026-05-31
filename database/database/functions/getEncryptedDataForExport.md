# Function: getEncryptedDataForExport()

> **getEncryptedDataForExport**(): `Promise`\<`string`\>

Defined in: [database/database.ts:357](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/database/database.ts#L357)

Builds a JSON backup string of encrypted data, salt, wraps, and optional safe preferences.

## Returns

`Promise`\<`string`\>

Stringified [EncryptedBackupPayload](../type-aliases/EncryptedBackupPayload.md).

## Throws

`"No data to export"` when encrypted blob or salt is missing.
