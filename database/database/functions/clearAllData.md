# Function: clearAllData()

> **clearAllData**(): `Promise`\<`void`\>

Defined in: [database/database.ts:414](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/database/database.ts#L414)

Permanently removes all stored app data (encrypted user, salt, safe prefs, wraps, biometric key).

## Returns

`Promise`\<`void`\>

## Remarks

Intended for self-destruct and account wipe flows only.
