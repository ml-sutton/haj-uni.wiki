# Function: getEncryptedDataForExport()

> **getEncryptedDataForExport**(): `Promise`\<`string`\>

Defined in: [database/database.ts:357](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/database/database.ts#L357)

Builds a JSON backup string of encrypted data, salt, wraps, and optional safe preferences.

## Returns

`Promise`\<`string`\>

Stringified [EncryptedBackupPayload](../wiki/database.database.TypeAlias.EncryptedBackupPayload).

## Throws

`"No data to export"` when encrypted blob or salt is missing.
