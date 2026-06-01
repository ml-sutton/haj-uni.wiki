# Function: clearAllData()

> **clearAllData**(): `Promise`\<`void`\>

Defined in: [database/database.ts:414](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/database/database.ts#L414)

Permanently removes all stored app data (encrypted user, salt, safe prefs, wraps, biometric key).

## Returns

`Promise`\<`void`\>

## Remarks

Intended for self-destruct and account wipe flows only.
