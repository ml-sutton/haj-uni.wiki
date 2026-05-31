# Function: importEncryptedBackup()

> **importEncryptedBackup**(`json`): `Promise`\<`void`\>

Defined in: [database/database.ts:389](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/database/database.ts#L389)

Restores local database keys from an export JSON string (e.g. Firestore download).

## Parameters

### json

`string`

Output from [getEncryptedDataForExport](getEncryptedDataForExport.md) or compatible backup.

## Returns

`Promise`\<`void`\>

## Throws

When backup format is invalid.

## Remarks

Overwrites encrypted blob, salt, wrap keys, and safe preferences when included.
