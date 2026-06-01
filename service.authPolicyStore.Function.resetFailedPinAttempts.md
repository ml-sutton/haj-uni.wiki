# Function: resetFailedPinAttempts()

> **resetFailedPinAttempts**(): `Promise`\<`void`\>

Defined in: [service/authPolicyStore.ts:77](https://github.com/ml-sutton/haj-uni/blob/47db3053ac032c21c5c3084ead481f6befee1f2e/service/authPolicyStore.ts#L77)

Resets the failed PIN attempt counter to zero (e.g. after successful unlock or quick exit).

## Returns

`Promise`\<`void`\>

Resolves when secure storage is updated.
