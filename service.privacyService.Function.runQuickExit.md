# Function: runQuickExit()

> **runQuickExit**(): `Promise`\<`void`\>

Defined in: [service/privacyService.ts:33](https://github.com/ml-sutton/haj-uni/blob/26b9c022807f5f093810d81976f41fcd6883a154/service/privacyService.ts#L33)

Persists in-memory state, then clears session and preference stores without destroying local DB files.

## Returns

`Promise`\<`void`\>

Resolves after safe prefs and encrypted user are flushed and stores are reset.

## Remarks

**Privacy:** Writes current data to disk before clearing memory—use when the user wants to hide the app quickly, not wipe data. Caller should navigate to login after this resolves.
