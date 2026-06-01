# Function: resetFailedPinAttempts()

> **resetFailedPinAttempts**(): `Promise`\<`void`\>

Defined in: [service/authPolicyStore.ts:77](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/service/authPolicyStore.ts#L77)

Resets the failed PIN attempt counter to zero (e.g. after successful unlock or quick exit).

## Returns

`Promise`\<`void`\>

Resolves when secure storage is updated.
