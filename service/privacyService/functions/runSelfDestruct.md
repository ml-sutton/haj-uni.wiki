# Function: runSelfDestruct()

> **runSelfDestruct**(): `Promise`\<`void`\>

Defined in: [service/privacyService.ts:121](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/privacyService.ts#L121)

Permanently wipes all local app data and resets preference defaults in memory.

## Returns

`Promise`\<`void`\>

Resolves after encrypted DB, salts, wrapped keys, and auth policy are cleared.

## Remarks

**Security:** Irreversible. Caller must call `clearAuth()` and navigate to onboarding (e.g. `/getStarted`). Does not sign out Firebase—that is separate.
