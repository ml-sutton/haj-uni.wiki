# Function: resetFailedPinAttempts()

> **resetFailedPinAttempts**(): `Promise`\<`void`\>

Defined in: [service/authPolicyStore.ts:77](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/authPolicyStore.ts#L77)

Resets the failed PIN attempt counter to zero (e.g. after successful unlock or quick exit).

## Returns

`Promise`\<`void`\>

Resolves when secure storage is updated.
