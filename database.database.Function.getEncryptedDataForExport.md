# Function: getEncryptedDataForExport()

> **getEncryptedDataForExport**(): `Promise`\<`string`\>

Defined in: [database/database.ts:357](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/database/database.ts#L357)

Builds a JSON backup string of encrypted data, salt, wraps, and optional safe preferences.

## Returns

`Promise`\<`string`\>

Stringified [EncryptedBackupPayload](../wiki/database.database.TypeAlias.EncryptedBackupPayload).

## Throws

`"No data to export"` when encrypted blob or salt is missing.
