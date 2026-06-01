# Function: clearAuthPolicyState()

> **clearAuthPolicyState**(): `Promise`\<`void`\>

Defined in: [service/authPolicyStore.ts:87](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/service/authPolicyStore.ts#L87)

Removes auth policy and failed-attempt counters from secure storage.

## Returns

`Promise`\<`void`\>

Resolves when both keys are cleared.

## Remarks

Typically invoked during privacyService.runSelfDestruct or full account wipe—not on ordinary logout unless data is being destroyed.
