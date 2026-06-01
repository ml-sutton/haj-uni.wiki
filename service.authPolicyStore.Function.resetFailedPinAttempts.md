# Function: resetFailedPinAttempts()

> **resetFailedPinAttempts**(): `Promise`\<`void`\>

Defined in: [service/authPolicyStore.ts:77](https://github.com/ml-sutton/haj-uni/blob/b9e9cbf79fc886be6afcabe067b4230df22a18cd/service/authPolicyStore.ts#L77)

Resets the failed PIN attempt counter to zero (e.g. after successful unlock or quick exit).

## Returns

`Promise`\<`void`\>

Resolves when secure storage is updated.
