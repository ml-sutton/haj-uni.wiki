# Function: clearAuthPolicyState()

> **clearAuthPolicyState**(): `Promise`\<`void`\>

Defined in: [service/authPolicyStore.ts:87](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/authPolicyStore.ts#L87)

Removes auth policy and failed-attempt counters from secure storage.

## Returns

`Promise`\<`void`\>

Resolves when both keys are cleared.

## Remarks

Typically invoked during privacyService.runSelfDestruct or full account wipe—not on ordinary logout unless data is being destroyed.
