# Function: clearAllData()

> **clearAllData**(): `Promise`\<`void`\>

Defined in: [database/database.ts:414](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/database/database.ts#L414)

Permanently removes all stored app data (encrypted user, salt, safe prefs, wraps, biometric key).

## Returns

`Promise`\<`void`\>

## Remarks

Intended for self-destruct and account wipe flows only.
