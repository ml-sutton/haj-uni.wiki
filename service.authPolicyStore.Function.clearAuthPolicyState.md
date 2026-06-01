# Function: clearAuthPolicyState()

> **clearAuthPolicyState**(): `Promise`\<`void`\>

Defined in: [service/authPolicyStore.ts:87](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/authPolicyStore.ts#L87)

Removes auth policy and failed-attempt counters from secure storage.

## Returns

`Promise`\<`void`\>

Resolves when both keys are cleared.

## Remarks

Typically invoked during privacyService.runSelfDestruct or full account wipe—not on ordinary logout unless data is being destroyed.
