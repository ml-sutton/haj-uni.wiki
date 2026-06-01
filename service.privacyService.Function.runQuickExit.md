# Function: runQuickExit()

> **runQuickExit**(): `Promise`\<`void`\>

Defined in: [service/privacyService.ts:33](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/privacyService.ts#L33)

Persists in-memory state, then clears session and preference stores without destroying local DB files.

## Returns

`Promise`\<`void`\>

Resolves after safe prefs and encrypted user are flushed and stores are reset.

## Remarks

**Privacy:** Writes current data to disk before clearing memory—use when the user wants to hide the app quickly, not wipe data. Caller should navigate to login after this resolves.
