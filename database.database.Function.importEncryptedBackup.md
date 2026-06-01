# Function: importEncryptedBackup()

> **importEncryptedBackup**(`json`): `Promise`\<`void`\>

Defined in: [database/database.ts:389](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/database/database.ts#L389)

Restores local database keys from an export JSON string (e.g. Firestore download).

## Parameters

### json

`string`

Output from [getEncryptedDataForExport](../wiki/database.database.Function.getEncryptedDataForExport) or compatible backup.

## Returns

`Promise`\<`void`\>

## Throws

When backup format is invalid.

## Remarks

Overwrites encrypted blob, salt, wrap keys, and safe preferences when included.
