# Function: clearAllData()

> **clearAllData**(): `Promise`\<`void`\>

Defined in: [database/database.ts:414](https://github.com/ml-sutton/haj-uni/blob/c4ea4cc873a026e84388ed4b0ddafcab8b40f471/database/database.ts#L414)

Permanently removes all stored app data (encrypted user, salt, safe prefs, wraps, biometric key).

## Returns

`Promise`\<`void`\>

## Remarks

Intended for self-destruct and account wipe flows only.
