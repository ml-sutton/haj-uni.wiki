# Function: runQuickExit()

> **runQuickExit**(): `Promise`\<`void`\>

Defined in: [service/privacyService.ts:33](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/service/privacyService.ts#L33)

Persists in-memory state, then clears session and preference stores without destroying local DB files.

## Returns

`Promise`\<`void`\>

Resolves after safe prefs and encrypted user are flushed and stores are reset.

## Remarks

**Privacy:** Writes current data to disk before clearing memory—use when the user wants to hide the app quickly, not wipe data. Caller should navigate to login after this resolves.
