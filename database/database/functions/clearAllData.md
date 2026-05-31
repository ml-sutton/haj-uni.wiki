# Function: clearAllData()

> **clearAllData**(): `Promise`\<`void`\>

Defined in: [database/database.ts:414](https://github.com/ml-sutton/haj-uni/blob/df88fcd96a9f918fb4688ccfe38e80772a25e190/database/database.ts#L414)

Permanently removes all stored app data (encrypted user, salt, safe prefs, wraps, biometric key).

## Returns

`Promise`\<`void`\>

## Remarks

Intended for self-destruct and account wipe flows only.
