# Function: runSelfDestruct()

> **runSelfDestruct**(): `Promise`\<`void`\>

Defined in: [service/privacyService.ts:121](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/service/privacyService.ts#L121)

Permanently wipes all local app data and resets preference defaults in memory.

## Returns

`Promise`\<`void`\>

Resolves after encrypted DB, salts, wrapped keys, and auth policy are cleared.

## Remarks

**Security:** Irreversible. Caller must call `clearAuth()` and navigate to onboarding (e.g. `/getStarted`). Does not sign out Firebase—that is separate.
